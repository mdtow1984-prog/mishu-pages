# mishu-pages — Upload-ready folder for GitHub (for mishu.shop)

নীচে ধাপে ধাপে নির্দেশনা দেয়া আছে — কিভাবে এই ফোল্ডারটি GitHub-এ আপলোড করে Cloudflare Pages-এ প্রকাশ করবেন, যাতে আপনার
অথরাইজড ডোমেইন (OAuth consent) হিসেবে mishu.shop/home, /terms, /privacy-policy কাজ করে।

## ফাইলগুলো
- `home/index.html` — Homepage content (Google Sites থেকে সংগ্রহ করা দৃশ্যমান টেক্সট)
- `terms/index.html` — Terms placeholder (Google Sites থেকে বডি টেক্সট পাওয়া যায়নি; এখানে আপনার আসল Terms পেস্ট করুন)
- `privacy-policy/index.html` — Privacy placeholder (Google Sites থেকে বডি টেক্সট পাওয়া যায়নি; এখানে আপনার আসল Privacy পেস্ট করুন)

> লক্ষ্য: যদি Terms এবং Privacy-এর আসল টেক্সট আপনার কাছে থাকে, এই দুই ফাইলের মাঝখানে পেস্ট করে দিন — তখন সম্পূর্ণ সফল হবে।

## GitHub-এ পোস্ট করার ধাপ (সহজ)
1. GitHub-এ লগইন করুন এবং একটি নতুন রিপোজিটরি তৈরি করুন, উদাহরণ: `mishu-pages`.
2. লোকাল ফোল্ডার (এই `mishu-pages`) আপনার কম্পিউটারে থাকলে:
   - `git init`
   - `git add .`
   - `git commit -m "Initial commit - pages for mishu.shop"`
   - `git branch -M main`
   - `git remote add origin https://github.com/<your-username>/mishu-pages.git`
   - `git push -u origin main`
   অথবা GitHub ওয়েব-ইউআই-তে Zip-ফাইল আপলোড করেও করতে পারেন (সরল উপায়)।

## Cloudflare Pages-এ সেটআপ
1. Cloudflare Dashboard-এ লগইন করুন → **Pages** → **Create a project**।
2. Git provider হিসাবে GitHub নির্বাচন করুন এবং আপনার `mishu-pages` রিপো অনুমতি দিন।
3. Project settings:
   - Framework: **None**
   - Build command: (ফাঁকা)
   - Build output directory: `/` অথবা `.`  
4. Deploy বাটনে ক্লিক করুন — Cloudflare Pages আপনার রিপো থেকে ডিপ্লয় করবে।
5. DNS: আপনার ডোমেইন `mishu.shop` Cloudflare-এ আছে বলে ধরে নিচ্ছি — নিশ্চিত করুন `Pages` রুট ডোমেইন সেট করা আছে (Custom domain)।
6. Cloudflare Pages-এ ডোমেইন হিসেবে `mishu.shop` কনফিগার করুন এবং প্রপার SSL/HTTPS নিশ্চিত করুন।

## URL গুলো হবে
- https://mishu.shop/home  → `home/index.html`
- https://mishu.shop/terms  → `terms/index.html`
- https://mishu.shop/privacy-policy  → `privacy-policy/index.html`

## পরের কাজ (Terms & Privacy যদি খালি থাকে)
1. Google Sites থেকে আপনার Terms এবং Privacy পেজের **কমপ্লিট টেক্সট** কপি করে এই ফাইলগুলোর মধ্যে পেস্ট করুন।
2. রিপোতে পরিবর্তন কমিট করে push করুন → Cloudflare Pages আবার auto-deploy করবে।

## সাহায্য চাইলে
আপনি যদি চান, আমি Terms এবং Privacy-এর জন্য আপনার Google Sites থেকে সম্পূর্ণ টেক্সট বের করে এখানে পেস্ট করে দিতে পারি — তবে আপনি যদি সেগুলো গোপন রাখতে চান, তাহলে নিজে পেস্ট করে দিন।
