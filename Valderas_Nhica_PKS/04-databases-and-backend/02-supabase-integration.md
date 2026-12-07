# Supabase Integration

> **Supabase** is an open-source Backend-as-a-Service (BaaS) that provides Auth, a PostgreSQL database, file Storage, Realtime channels, and Edge Functions — all accessible via a single JavaScript/TypeScript client.

---

## Table of Contents
1. [Supabase as a BaaS Overview](#1-supabase-as-a-baas-overview)
2. [Client Setup (@supabase/supabase-js)](#2-client-setup-supabasesupabase-js)
3. [Authentication](#3-authentication)
4. [Database: CRUD & Queries](#4-database-crud--queries)
5. [Row Level Security (RLS)](#5-row-level-security-rls)
6. [Database Triggers](#6-database-triggers)
7. [Storage](#7-storage)
8. [Realtime Channels](#8-realtime-channels)
9. [Edge Functions with Deno](#9-edge-functions-with-deno)
10. [External References](#external-references)

---

## 1. Supabase as a BaaS Overview

```
┌────────────────────────────────────────────────────┐
│                  Your Application                  │
│         (Next.js / React Native / Flutter)         │
└──────────────────────┬─────────────────────────────┘
                       │ @supabase/supabase-js
┌──────────────────────▼─────────────────────────────┐
│                  Supabase Platform                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────┐ │
│  │   Auth   │ │ Database │ │ Storage  │ │  RT   │ │
│  │ (GoTrue) │ │(Postgres)│ │  (S3-   │ │Channe-│ │
│  │          │ │          │ │compat.) │ │  ls   │ │
│  └──────────┘ └──────────┘ └──────────┘ └───────┘ │
│  ┌──────────────────────────────────────────────┐  │
│  │           Edge Functions (Deno)              │  │
│  └──────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────┘
```

| Service | Purpose | Underlying Tech |
|---|---|---|
| **Auth** | User sign-up, sign-in, sessions, OAuth | GoTrue |
| **Database** | Full PostgreSQL with REST & GraphQL | PostgreSQL 15+ |
| **Storage** | Bucket-based file hosting, CDN | S3-compatible |
| **Realtime** | WebSocket subscriptions on DB changes | Phoenix Channels |
| **Edge Functions** | Serverless functions close to users | Deno |

---

## 2. Client Setup (@supabase/supabase-js)

### Installation

```bash
npm install @supabase/supabase-js
# or
yarn add @supabase/supabase-js
```

### Creating the Client (Singleton Pattern)

```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js';

const supabaseUrl  = process.env.NEXT_PUBLIC_SUPABASE_URL!;
const supabaseAnonKey = process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!;

export const supabase = createClient(supabaseUrl, supabaseAnonKey, {
  auth: {
    persistSession: true,       // persist session in localStorage
    autoRefreshToken: true,     // auto-refresh JWT before expiry
    detectSessionInUrl: true,   // for OAuth redirect flows
  },
});
```

### Environment Variables

```env
# .env.local (Next.js)
NEXT_PUBLIC_SUPABASE_URL=https://xyzabc.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Server-side only (never expose to client)
SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

> **Warning:** The `SERVICE_ROLE_KEY` bypasses RLS. Only use it server-side (Edge Functions, API routes).

---

## 3. Authentication

### 3.1 Email & Password

```typescript
// Sign Up
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: 'SecurePassword123!',
  options: {
    data: { full_name: 'Jane Doe' }, // stored in auth.users.raw_user_meta_data
  },
});

// Sign In
const { data, error } = await supabase.auth.signInWithPassword({
  email: 'user@example.com',
  password: 'SecurePassword123!',
});

// Sign Out
await supabase.auth.signOut();
```

### 3.2 OAuth (Google, GitHub, etc.)

```typescript
// Redirect-based OAuth
const { data, error } = await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: {
    redirectTo: `${window.location.origin}/auth/callback`,
    scopes: 'email profile',
  },
});
```

### 3.3 Magic Link (Passwordless)

```typescript
const { data, error } = await supabase.auth.signInWithOtp({
  email: 'user@example.com',
  options: {
    emailRedirectTo: `${window.location.origin}/auth/callback`,
  },
});
```

### 3.4 Session Management

```typescript
// Get current session
const { data: { session } } = await supabase.auth.getSession();

// Listen for auth state changes
supabase.auth.onAuthStateChange((event, session) => {
  if (event === 'SIGNED_IN')  console.log('User signed in:', session?.user);
  if (event === 'SIGNED_OUT') console.log('User signed out');
  if (event === 'TOKEN_REFRESHED') console.log('Token refreshed');
});
```

| Auth Method | Use Case | Notes |
|---|---|---|
| Email/Password | Standard sign-up flow | Requires email confirmation |
| OAuth | Social login (Google, GitHub) | Configure provider in Supabase dashboard |
| Magic Link | Passwordless, quick onboarding | OTP sent via email |
| Phone OTP | Mobile-first apps | Requires Twilio config |

---

## 4. Database: CRUD & Queries

```typescript
// SELECT with filter
const { data, error } = await supabase
  .from('posts')
  .select('id, title, created_at, profiles(full_name)')  // foreign key join
  .eq('published', true)
  .order('created_at', { ascending: false })
  .limit(10);

// INSERT
const { data, error } = await supabase
  .from('posts')
  .insert({ title: 'Hello World', content: 'Body text', user_id: session.user.id })
  .select();

// UPDATE
const { data, error } = await supabase
  .from('posts')
  .update({ title: 'Updated Title' })
  .eq('id', postId)
  .select();

// DELETE
const { error } = await supabase
  .from('posts')
  .delete()
  .eq('id', postId);

// UPSERT (insert or update on conflict)
const { data, error } = await supabase
  .from('profiles')
  .upsert({ id: userId, full_name: 'Jane Doe', updated_at: new Date() });
```

---

## 5. Row Level Security (RLS)

RLS enforces access control **at the database level**, making it impossible to bypass via the client SDK.

### Enable RLS on a Table

```sql
-- In Supabase SQL Editor
ALTER TABLE posts ENABLE ROW LEVEL SECURITY;
```

### Common RLS Policy Patterns

```sql
-- 1. Users can only read their own rows
CREATE POLICY "Users read own posts"
  ON posts FOR SELECT
  USING (auth.uid() = user_id);

-- 2. Anyone can read published posts
CREATE POLICY "Public read published posts"
  ON posts FOR SELECT
  USING (published = true);

-- 3. Authenticated users can insert (their own)
CREATE POLICY "Auth users can create posts"
  ON posts FOR INSERT
  TO authenticated
  WITH CHECK (auth.uid() = user_id);

-- 4. Users can update only their own posts
CREATE POLICY "Users update own posts"
  ON posts FOR UPDATE
  USING (auth.uid() = user_id)
  WITH CHECK (auth.uid() = user_id);

-- 5. Admin role bypass (use service role key server-side instead)
CREATE POLICY "Admins have full access"
  ON posts FOR ALL
  USING (auth.jwt() ->> 'role' = 'admin');
```

| Clause | Applies To | Purpose |
|---|---|---|
| `USING` | SELECT, UPDATE, DELETE | Filter rows visible to the user |
| `WITH CHECK` | INSERT, UPDATE | Validate new/modified row values |
| `TO` | Any | Restrict policy to a specific role |

### Helper Functions in Policies

```sql
auth.uid()          -- UUID of the authenticated user
auth.jwt()          -- Full JWT payload as JSONB
auth.role()         -- Role claim from the JWT ('anon' | 'authenticated')
auth.email()        -- Email from JWT
```

---

## 6. Database Triggers

Triggers allow automatic actions on `INSERT`, `UPDATE`, or `DELETE`.

### Auto-Create Profile on Sign-Up

```sql
-- Function executed by the trigger
CREATE OR REPLACE FUNCTION public.handle_new_user()
RETURNS trigger AS $$
BEGIN
  INSERT INTO public.profiles (id, full_name, avatar_url)
  VALUES (
    NEW.id,
    NEW.raw_user_meta_data ->> 'full_name',
    NEW.raw_user_meta_data ->> 'avatar_url'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Attach trigger to auth.users
CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE PROCEDURE public.handle_new_user();
```

### Auto-Update `updated_at` Column

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_updated_at
  BEFORE UPDATE ON posts
  FOR EACH ROW EXECUTE PROCEDURE update_updated_at_column();
```

---

## 7. Storage

```typescript
// Upload a file
const { data, error } = await supabase.storage
  .from('avatars')
  .upload(`${userId}/avatar.jpg`, file, {
    cacheControl: '3600',
    upsert: true,
    contentType: 'image/jpeg',
  });

// Get public URL
const { data } = supabase.storage
  .from('avatars')
  .getPublicUrl(`${userId}/avatar.jpg`);
// data.publicUrl = "https://xyzabc.supabase.co/storage/v1/object/public/avatars/..."

// List files in a bucket
const { data, error } = await supabase.storage
  .from('documents')
  .list('folder/', { limit: 100, offset: 0, sortBy: { column: 'name', order: 'asc' } });

// Delete a file
const { error } = await supabase.storage
  .from('avatars')
  .remove([`${userId}/avatar.jpg`]);
```

### Storage RLS Policy Example (SQL)

```sql
-- Allow authenticated users to upload to their own folder
CREATE POLICY "User can upload own avatar"
  ON storage.objects FOR INSERT
  TO authenticated
  WITH CHECK (bucket_id = 'avatars' AND auth.uid()::text = (storage.foldername(name))[1]);
```

---

## 8. Realtime Channels

```typescript
// Subscribe to all changes on the 'messages' table
const channel = supabase
  .channel('messages-realtime')
  .on(
    'postgres_changes',
    { event: '*', schema: 'public', table: 'messages', filter: `room_id=eq.${roomId}` },
    (payload) => {
      if (payload.eventType === 'INSERT') addMessage(payload.new);
      if (payload.eventType === 'UPDATE') updateMessage(payload.new);
      if (payload.eventType === 'DELETE') removeMessage(payload.old);
    }
  )
  .subscribe((status) => {
    console.log('Realtime status:', status); // SUBSCRIBED | CHANNEL_ERROR
  });

// Broadcast (send ephemeral messages without DB persistence)
channel.send({ type: 'broadcast', event: 'cursor_move', payload: { x: 100, y: 200 } });

// Unsubscribe on cleanup
return () => { supabase.removeChannel(channel); };
```

---

## 9. Edge Functions with Deno

Edge Functions run on Deno at the edge (close to users), useful for webhooks, custom auth logic, or third-party API calls.

### Directory Structure

```
supabase/
└── functions/
    ├── send-welcome-email/
    │   └── index.ts
    └── stripe-webhook/
        └── index.ts
```

### Example Edge Function

```typescript
// supabase/functions/send-welcome-email/index.ts
import { serve } from 'https://deno.land/std@0.177.0/http/server.ts';
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

serve(async (req: Request) => {
  const { user } = await req.json();

  // Access secrets via Deno.env
  const resendApiKey = Deno.env.get('RESEND_API_KEY')!;

  const res = await fetch('https://api.resend.com/emails', {
    method: 'POST',
    headers: { Authorization: `Bearer ${resendApiKey}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({
      from: 'hello@myapp.com',
      to: user.email,
      subject: 'Welcome!',
      html: `<h1>Welcome, ${user.full_name}!</h1>`,
    }),
  });

  const data = await res.json();
  return new Response(JSON.stringify(data), {
    headers: { 'Content-Type': 'application/json' },
    status: 200,
  });
});
```

### Deploy & Invoke

```bash
# Install Supabase CLI
npm install -g supabase

# Link project
supabase link --project-ref xyzabc

# Deploy function
supabase functions deploy send-welcome-email

# Set secrets
supabase secrets set RESEND_API_KEY=re_xxxxx

# Invoke locally
supabase functions serve
curl -X POST http://localhost:54321/functions/v1/send-welcome-email \
  -H "Authorization: Bearer <anon_key>" \
  -d '{"user": {"email": "test@test.com", "full_name": "Jane"}}'
```

---

## External References

1. [Supabase Official Docs](https://supabase.com/docs) — Comprehensive guides for all services
2. [@supabase/supabase-js GitHub](https://github.com/supabase/supabase-js) — Client library source and changelog
3. [Supabase RLS Deep Dive](https://supabase.com/docs/guides/auth/row-level-security) — Official RLS policy guide with examples

---

*← [Back to README](../README.md) · Next: [Python Flask APIs](./03-python-flask-apis.md) →*
