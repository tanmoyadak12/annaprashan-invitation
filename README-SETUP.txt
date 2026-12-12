# অন্নপ্রাশন ডিজিটাল নিমন্ত্রণ — GitHub Pages Template

## ফাইলের গঠন

- `index.html` — সম্পূর্ণ ডিজাইন, অ্যানিমেশন ও JavaScript
- `data/child.json` — শিশুর নাম, পদবি, ছবি ও পরিচিতি
- `data/parents.json` — মা ও বাবার নাম
- `data/grandparents.json` — দাদু, ঠাকুমা, দাদামশাই, দিদা ও অন্যান্য আত্মীয়
- `data/event.json` — তারিখ, সময়, স্থান, ঠিকানা, Maps link ও ফোন
- `data/invitation.json` — নিমন্ত্রণের লেখা ও আমন্ত্রণকারীর নাম
- `data/media.json` — পরিবারের ছবি, ঐচ্ছিক চরিত্রের ছবি ও গান
- `assets/images/` — শিশুর ও পরিবারের ছবি রাখার ফোল্ডার
- `assets/music/` — ব্যাকগ্রাউন্ড মিউজিক রাখার ফোল্ডার

## শিশুর ছবি যোগ করার নিয়ম

1. শিশুর ছবি `assets/images/` ফোল্ডারে রাখুন।
2. ছবির নাম দিন `child.jpg` (অথবা `child.png`)।
3. `data/child.json` খুলে `childPhoto`-তে সঠিক path লিখুন:
   `"childPhoto": "assets/images/child.jpg"`
4. পরিবারের ছবি চাইলে `assets/images/family.jpg` রাখুন এবং `data/media.json`-এ `familyPhoto`-তে path লিখুন।

## তথ্য পরিবর্তন

প্রতিটি JSON ফাইল আলাদা করে খুলে নমুনা লেখাগুলোর জায়গায় প্রকৃত তথ্য লিখুন। যে তথ্য ব্যবহার করবেন না, সেই field ফাঁকা string (`""`) রাখুন। `otherFamily`-তে একাধিক আত্মীয় যোগ করা যায়, যেমন:

```json
"otherFamily": [
  { "role": "কাকু", "name": "নাম" },
  { "role": "পিসি", "name": "নাম" }
]
```

তারিখ `eventDateTime`-এ ISO format-এ লিখুন, যেমন:
`2027-03-07T11:30:00+05:30`

Google Maps-এর সম্পূর্ণ `https://` লিংক `mapsLink`-এ দিন। গান `assets/music/`-এ রেখে `data/media.json`-এর `music`-এ path দিন। ব্রাউজারের autoplay নিয়মের কারণে গান চালু করতে দর্শকের ট্যাপ লাগবে।

## GitHub Pages-এ প্রকাশ

পুরো ZIP extract করে সব ফাইল ও ফোল্ডার একই কাঠামোয় GitHub repository-র root-এ upload করুন। শুধু `index.html` দিলে হবে না—`data`, `assets/images` ও `assets/music` ফোল্ডারও upload করতে হবে।

**গুরুত্বপূর্ণ:** JSON ফাইল `fetch()` দিয়ে লোড হয়, তাই `index.html`-কে সরাসরি ফোনের File Manager থেকে খুললে JSON লোড নাও হতে পারে। GitHub Pages বা অন্য HTTP web server-এ চালান।

## অ্যানিমেশন

মূল bird-delivery, envelope-opening, floating effects, reveal transitions ও countdown রাখা হয়েছে। কিছু rendering refinement যোগ করা হয়েছে। ডিভাইসে Reduce Motion চালু থাকলে অ্যানিমেশন কমে যাবে।
