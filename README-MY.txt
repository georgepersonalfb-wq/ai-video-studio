AI VIDEO STUDIO PWA — စတင်အသုံးပြုနည်း

ဒီ ZIP သည် PWA starter ဖြစ်သည်။ Android Chrome မှာ Website တစ်ခုအဖြစ်တင်ပြီး Home Screen သို့ Install လုပ်နိုင်သည်။

အရေးကြီး:
- ဒီဗားရှင်းမှာ Prompt Builder, Project သိမ်းဆည်းခြင်း, JSON Backup, PWA offline shell ပါဝင်သည်။
- AI Video ကို အမှန်တကယ် render လုပ်ပေးသည့် Cloud Provider မချိတ်ရသေးပါ။ UI က AI Video ထုတ်ပြီးပြီဟု မဟန်ဆောင်ပါ။
- Image-to-Video ရွေးချယ်မှုသည် reference image ကိုရွေးပြီး prompt ပြင်ဆင်ရန်ဖြစ်သည်။ အမှန်တကယ် animation generation မဟုတ်သေးပါ။
- PWA install/offline အတွက် HTTPS hosting လိုသည်။

တင်ရန်:
1. ZIP ကို Extract လုပ်ပါ။
2. GitHub account မှာ New public repository ဖန်တီးပါ။
3. Extract လုပ်ထားတဲ့ ဖိုင်များအားလုံးကို repository root ထဲ Upload files ဖြင့် တင်ပါ။
4. Repository Settings > Pages > Deploy from a branch > main > /(root) > Save ကိုရွေးပါ။
5. GitHub Pages URL ကို Android Chrome မှာဖွင့်ပါ။
6. Chrome menu (⋮) > Install app သို့မဟုတ် Add to Home screen ကိုနှိပ်ပါ။

နောက်အဆင့်:
အခမဲ့ quota ရနိုင်သော AI video provider ကို backend proxy ဖြင့်ချိတ်ဆက်ရန်လိုသည်။ Provider ၏ လက်ရှိ free plan, region availability, API terms ကိုစစ်ဆေးပြီးမှ ချိတ်ဆက်ပါ။ API secret ကို public frontend ထဲ မထည့်ပါနှင့်။
