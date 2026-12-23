-- Database: PostgreSQL
-- Catatan: Autentikasi (credentials/OAuth/session) ditangani library Auth
-- (mis. Better Auth / Auth.js / Supabase Auth), jangan bikin hashing manual sendiri.

-- 1. ENUM TYPES
CREATE TYPE media_type AS ENUM ('ANIME', 'MANGA');
CREATE TYPE media_status AS ENUM ('RELEASING', 'FINISHED', 'NOT_YET_RELEASED', 'HIATUS', 'CANCELLED');
CREATE TYPE unit_label AS ENUM ('EPISODE', 'CHAPTER');
CREATE TYPE user_role AS ENUM ('USER', 'MOD', 'ADMIN');
CREATE TYPE tag_category AS ENUM ('GENRE', 'THEME');
CREATE TYPE relation_type AS ENUM ('SEQUEL', 'PREQUEL', 'SIDE_STORY', 'ADAPTATION', 'SPIN_OFF');
CREATE TYPE library_status AS ENUM ('PLANNING', 'CURRENT', 'COMPLETED', 'PAUSED', 'DROPPED');
CREATE TYPE activity_type AS ENUM ('PROGRESS_UPDATED', 'STATUS_CHANGED', 'RATING_CHANGED', 'COMPLETED', 'REVIEWED');
CREATE TYPE report_target AS ENUM ('COMMENT', 'REVIEW');
CREATE TYPE report_status AS ENUM ('OPEN', 'RESOLVED', 'DISMISSED');

-- 2. USERS & COLD START
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  username VARCHAR(30) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  avatar_url TEXT,
  role user_role NOT NULL DEFAULT 'USER',
  show_nsfw BOOLEAN NOT NULL DEFAULT FALSE,
  onboarding_done BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. MEDIA CATALOG
CREATE TABLE media_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  external_source VARCHAR(30) NOT NULL, -- mis. 'anilist' | 'jikan' | 'manual'
  external_id VARCHAR(64) NOT NULL,
  slug VARCHAR(160) UNIQUE NOT NULL,
  type media_type NOT NULL,
  title_canonical VARCHAR(255) NOT NULL,
  title_english VARCHAR(255),
  title_romaji VARCHAR(255),
  synopsis TEXT,
  cover_url TEXT,
  banner_url TEXT,
  trailer_url TEXT, -- URL resmi saja
  status media_status NOT NULL,
  release_year SMALLINT,
  total_units INT CHECK (total_units IS NULL OR total_units > 0), -- NULL = ongoing/unknown
  unit_type unit_label NOT NULL,
  is_nsfw BOOLEAN NOT NULL DEFAULT FALSE,
  -- Denormalisasi terkontrol: diupdate di dalam transaksi saat rating berubah
  avg_rating NUMERIC(4,2) NOT NULL DEFAULT 0,
  rating_count INT NOT NULL DEFAULT 0,
  weighted_score NUMERIC(4,2) NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (external_source, external_id)
);

CREATE TABLE media_aliases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  alias VARCHAR(255) NOT NULL
);
CREATE INDEX idx_media_aliases_lower ON media_aliases (LOWER(alias));

CREATE TABLE tags (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug VARCHAR(64) UNIQUE NOT NULL,
  name VARCHAR(64) NOT NULL,
  category tag_category NOT NULL
);

CREATE TABLE media_tags (
  media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  tag_id UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (media_id, tag_id)
);

CREATE TABLE user_preferred_tags (
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  tag_id UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (user_id, tag_id)
);

CREATE TABLE creators (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(120) UNIQUE NOT NULL
);

CREATE TABLE media_creators (
  media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  creator_id UUID NOT NULL REFERENCES creators(id) ON DELETE CASCADE,
  role VARCHAR(30) NOT NULL, -- 'STUDIO' | 'AUTHOR' | 'ARTIST'
  PRIMARY KEY (media_id, creator_id, role)
);

CREATE TABLE media_external_links (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  platform_name VARCHAR(60) NOT NULL,
  url TEXT NOT NULL,
  is_official BOOLEAN NOT NULL DEFAULT TRUE
);

CREATE TABLE media_relations (
  source_media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  target_media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  relation relation_type NOT NULL,
  PRIMARY KEY (source_media_id, target_media_id)
);

-- 4. LIBRARY TRACKER & ACTIVITY LOG (NO progress_percent COLUMN!)
CREATE TABLE library_entries (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  status library_status NOT NULL,
  current_unit INT NOT NULL DEFAULT 0 CHECK (current_unit >= 0),
  rewatch_count INT NOT NULL DEFAULT 0 CHECK (rewatch_count >= 0),
  started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (user_id, media_id)
);
CREATE INDEX idx_library_user_status ON library_entries (user_id, status);

CREATE TABLE activity_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  action activity_type NOT NULL,
  meta JSONB NOT NULL DEFAULT '{}'::jsonb, -- mis. {"from": 7, "to": 8}
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_activity_user_time ON activity_logs (user_id, created_at DESC);

-- 5. RATINGS & REVIEWS
CREATE TABLE ratings_reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  score_overall SMALLINT NOT NULL CHECK (score_overall BETWEEN 1 AND 10),
  score_story SMALLINT CHECK (score_story IS NULL OR score_story BETWEEN 1 AND 10),
  score_visual SMALLINT CHECK (score_visual IS NULL OR score_visual BETWEEN 1 AND 10),
  score_pacing SMALLINT CHECK (score_pacing IS NULL OR score_pacing BETWEEN 1 AND 10),
  review_body TEXT,
  progress_snapshot INT NOT NULL DEFAULT 0, -- snapshot unit saat ulasan dibuat/diedit
  is_spoiler BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (user_id, media_id)
);

-- 6. EP/CH-LOCKED DISCUSSIONS & MODERATION
CREATE TABLE discussion_threads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  unit_number INT NOT NULL CHECK (unit_number >= 0), -- 0 = Umum
  title VARCHAR(180) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (media_id, unit_number)
);

CREATE TABLE comments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  thread_id UUID NOT NULL REFERENCES discussion_threads(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  parent_comment_id UUID REFERENCES comments(id) ON DELETE CASCADE,
  body TEXT NOT NULL,
  is_spoiler BOOLEAN NOT NULL DEFAULT FALSE,
  upvotes_count INT NOT NULL DEFAULT 0,
  is_deleted BOOLEAN NOT NULL DEFAULT FALSE, -- soft delete agar balasan aman
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_comments_thread_time ON comments (thread_id, created_at DESC);

CREATE TABLE comment_votes (
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  comment_id UUID NOT NULL REFERENCES comments(id) ON DELETE CASCADE,
  PRIMARY KEY (user_id, comment_id)
);

CREATE TABLE reports (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  reporter_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  target_type report_target NOT NULL,
  target_id UUID NOT NULL,
  reason TEXT NOT NULL,
  status report_status NOT NULL DEFAULT 'OPEN',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 7. CUSTOM LISTS
CREATE TABLE custom_lists (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(100) NOT NULL,
  slug VARCHAR(120) NOT NULL,
  description TEXT,
  is_public BOOLEAN NOT NULL DEFAULT TRUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (user_id, slug)
);

CREATE TABLE custom_list_items (
  list_id UUID NOT NULL REFERENCES custom_lists(id) ON DELETE CASCADE,
  media_id UUID NOT NULL REFERENCES media_items(id) ON DELETE CASCADE,
  position INT NOT NULL DEFAULT 0,
  note VARCHAR(280),
  PRIMARY KEY (list_id, media_id)
);