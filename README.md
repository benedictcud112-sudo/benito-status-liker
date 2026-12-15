# BENITO STATUS LIKER

A responsive dashboard prototype for organising WhatsApp status reaction preferences.

## Run locally
```bash
npm install
npm run dev
```

## Important scope note
This is a web dashboard prototype. It does not connect to WhatsApp, read statuses, access contacts, or send reactions. Contact labels and preferences are saved in the current browser using local storage. A separate Android companion app with explicit user permissions would be required for any supported on-device workflow.

## Build
```bash
npm run build
```


## Supabase Authentication setup
1. Create a Supabase project at https://supabase.com/dashboard.
2. In Project Settings → API, copy the Project URL and anon/public key.
3. In Vercel → this project → Settings → Environment Variables, add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` for Production, Preview, and Development, then redeploy.
4. In Supabase → Authentication → URL Configuration, set the Site URL to your Vercel production URL and add your Vercel preview URL(s) to Redirect URLs.

Never expose the Supabase service-role key in frontend code. Contact and preference cloud-sync will be implemented separately; those settings remain browser-local until then.
