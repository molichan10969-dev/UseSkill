---
name: awesome-design-md
description: Acuan gaya desain brand terkenal dari koleksi DESIGN.md (134 brand) untuk membangun UI yang mengikuti bahasa visual brand tertentu.
---

## Adaptasi Muse

Skill ini terpasang di `~/workspace/custom-skills/awesome-design-md/`. Isinya koleksi 134 file DESIGN.md dari repo VoltAgent/awesome-design-md (lisensi MIT), masing-masing mengekstrak sistem desain satu brand terkenal: token warna, tipografi, jarak, bentuk, komponen, dan aturan do's and don'ts, dalam format DESIGN.md (frontmatter YAML berisi token, lalu bagian Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Components, Do's and Don'ts, Responsive Behavior, Iteration Guide). File per brand ada di `references/brands/<nama-brand>.md`.

## Cara memakai

1. Pengguna menyebut brand acuan, misalnya "buat landing page gaya Linear" atau "dashboard seperti Stripe". Bila pengguna hanya menyebut suasana tanpa brand, tawarkan 2 sampai 3 brand dari indeks yang paling dekat suasananya, jangan memilih diam diam.
2. Baca HANYA file brand yang diminta di `references/brands/`. Jangan memuat banyak file brand sekaligus; itu boros token dan mencampur bahasa visual. Pengecualian: pengguna secara eksplisit meminta membandingkan dua brand, baca dua file itu saja.
3. Terapkan token dan aturan file itu pada UI yang dibangun: warna persis dari token, skala tipografi, radius dan bentuk, gaya komponen beserta state-nya, prinsip layout, dan larangan di bagian Do's and Don'ts. Bagian Iteration Guide di akhir file memberi urutan penerapan yang disarankan penulisnya.
4. Nyatakan kepada pengguna brand acuan yang dipakai dan penyesuaian yang dilakukan untuk produknya, misalnya warna aksen diganti warna brand pengguna sendiri bila diminta.

## Batas pemakaian

- File-file ini adalah analisis gaya dari tampilan publik brand, bukan pedoman brand resmi dan bukan izin memakai merek. Pakai sebagai acuan bahasa visual (warna, tipografi, jarak, komponen), bukan untuk menyalin logo, nama, atau identitas brand tersebut, dan jangan membuat UI yang mengaku atau terkesan sebagai produk brand itu.
- Token mencerminkan tampilan situs brand saat file dibuat dan bisa berubah; untuk keputusan penting, verifikasi ke situs brand saat ini.
- Keluaran mengikuti aturan gaya token-saver, termasuk larangan em dash dalam teks ke pengguna. Em dash di dalam file brand upstream dibiarkan apa adanya.

## Presedensi terhadap skill desain lain

- awesome-design-md: acuan gaya brand tertentu yang sudah ada, saat pengguna ingin UI mengikuti bahasa visual brand itu.
- ui-ux-pro-max: menghasilkan sistem desain baru dari nol berdasarkan jenis produk dan industri, tanpa brand acuan.
- unslop: memperbaiki UI yang sudah ada dan terasa generik buatan AI.
- web-design-guidelines: meninjau kepatuhan UI terhadap pedoman aksesibilitas dan UX.
- logo-design: membuat logo dan brand mark. diagram-design: membuat diagram.
- Bila pengguna meminta gaya brand tertentu sekaligus sistem desain baru, mulai dari file brand di skill ini, lalu sesuaikan dengan kebutuhan produk; ui-ux-pro-max tidak perlu dijalankan.

## Indeks brand (134)

File di `references/brands/` dengan nama persis berikut (tambah `.md`):

1win, airbnb, airtable, algolia, aljazeera, anthropic, apple, arc, basecamp, binance, bitbucket, bmw, bmw-m, bugatti, cal, character, chase, circleci, claude, clay, clickhouse, cohere, coinbase, composio, cursor, databricks, deepseek, dell-1996, deloitte, dji, docker, dribbble, elevenlabs, expo, ferrari, figma, framer, gamma, gemini, ghost, gitbook, github, gitlab, hashicorp, hp, huggingface, ibm, intercom, jenkins, jobright, kraken, lamborghini, langchain, linear.app, loom, lovable, mastercard, mckinsey, mercury, meta, midjourney, minimax, mintlify, miro, mistral.ai, mixpanel, monday, mongodb, mydealz, nerdwallet, netlify, nike, nintendo-2001, notion, nuxt, nvidia, ollama, openai, opencode.ai, oracle, oura, palantir, paypal, perplexity, pinterest, planetscale, playstation, posthog, prisma, ramp, raycast, renault, replicate, replit, resend, retool, revolut, runwayml, sanity, sap, sentry, shopify, sketch, slack, snowflake, spacex, spotify, squareup, starbucks, storybook, stripe, suno, supabase, superhuman, svelte, tailwindcss, tesla, theverge, threads, todoist, together.ai, uber, v0, vercel, vite, vodafone, voltagent, warp, webflow, wired, wise, x.ai, ysl, zapier.

Brand yang diminta pengguna tetapi tidak ada di indeks: katakan terus terang tidak ada, tawarkan brand terdekat suasananya dari indeks, atau hasilkan sistem desain baru dengan ui-ux-pro-max. Jangan mengarang file DESIGN.md brand yang tidak ada seolah berasal dari koleksi ini.
