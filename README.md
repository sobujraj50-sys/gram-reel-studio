# গ্রাম রিল স্টুডিও v2.0

"গামছা কাকার গ্রাম" সিরিজের Facebook রিল বানানোর প্রোডাকশন স্টুডিও (PWA, অফলাইনে চলে)।

**অ্যাপ:** https://sobujraj50-sys.github.io/gram-reel-studio/

**ব্যবহারের টিউটোরিয়াল:** https://claude.ai/artifact/WSookXEoNW6CTvUEqQ57Kx

## স্থায়ী ডেটা — এই repo-তেই
| ফাইল | কী থাকে |
|---|---|
| `data/characters.json` | সব ক্যারেক্টার: নাম, @নাম, Lock বর্ণনা, স্বভাব, প্রিয় বাক্য |
| `img/` | Lock Sheet ছবি ও পর্বের first frame |
| `data/studio.json` | পর্ব, ক্লিপ, ক্যাপশন, সূচি, Flow হিসাব, ভুলের খাতার নিয়ম |
| `data/ideas.json` | গল্পের আইডিয়া ব্যাংক |

অ্যাপে কিছু বদলালে বা নতুন ক্যারেক্টার যোগ করলে **"GitHub-এ সেভ করুন"** চাপুন — সরাসরি এই repo-তে commit হয়।
এর জন্য একবার অ্যাপের "GitHub ও ব্যাকআপ" ট্যাবে একটা fine-grained token দিন (শুধু এই repo, Contents: Read and write)।

## ফিচার
- ক্যারেক্টার লাইব্রেরি ও নতুন ক্যারেক্টার (Lock বর্ণনা বানানোর সাহায্যকারী সহ)
- Google Flow prompt বানানো — Nano Banana, Frames, Ingredients, Extend
- পর্ব পরিকল্পনা: হুক → সমস্যা → চেষ্টা → পাঞ্চ, QC চেকলিস্ট, Flow হিসাব
- পোস্টের সূচি, আইডিয়া ব্যাংক
- বাংলা + English ক্যাপশন, ভয়েস স্ক্রিপ্ট, সাবটাইটেল (.srt)
- ভুলের খাতা: নতুন ভুল লিখলে তা সব prompt-এ নিয়ম হয়ে বসে
