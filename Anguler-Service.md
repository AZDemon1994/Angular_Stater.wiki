Website Global Function တွေ Data တွေ အတွက် Service တွေ အသုံးပြုရတယ်။ အဲဒီအတွက် Service ထဲက Function တွေ Data တွေကို ကြိုက်တဲ့ Component မှ ယူသုံးနိုင်။

### To Create Service
1. Service Create လုပ်လိုတဲ့ folder ထဲကိုသွား
2. ng g s {Service Name} နဲ့ ကြေညာ..
3. app.module.ts မှာ Service Import လုပ်
4. app.module.ts က @NgModule > providers ထဲမှာ ကြေညာပေး

### To Used Service
1. အသုံးပြုမယ့် Component ထဲမှာ Service ကို import လုပ်
2. service အတွက် constructor တည်ဆောက်ပေးရတယ်။
အဲဒါက အသုံးပြုမယ့် component ထဲမှာ `constructor(private mySer:{NewService}){}` လို့ တည်ဆောက်လိုက်ရုံဘဲ။
3. ပြီးသွားရင် `mySer.{function_Name}` စသည်ဖြင့်နဲ့ ခေါ်သုံးနိုင်ပါပြီ။
