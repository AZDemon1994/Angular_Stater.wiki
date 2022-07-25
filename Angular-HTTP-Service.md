http request တွေ response တွေ ပြုလုပ်နိုင်ဖို့၊ Server Side နဲ့ ချိတ်ဆက်အလုပ်, လုပ်နိုင်ဖို့အတွက် Angular HTTP Module ကို အသုံးပြုရပါတယ်။ 

### Initial Setup
* app.module.ts ထဲမှာ BrowserModule ရဲ့ အောက်မှာ HttpClientModule ကိုထည့်ပေးရ။
* `import { HttpClientModule } from '@angular/common/http';` ဒီကုဒ်နဲ့ ထည့်နိုင်။
* ပြီးရင် app.module.ts ထဲက @NgModule > imports ထဲက BrowserModule ရဲ့ အောက်မှာ HttpClinetModule ကိုကြေညာပေး။
* အသုံးပြုမယ့် component (or) Service ထဲမှာ HttpClient ကို `import { HttpClient } from '@angular/common/http';` ဒီကုဒ်နဲ့ import လုပ်ပေး။
* component (or) Service ထဲက constructor မှာ ဒီကုဒ်နဲ့ ကြေညာပေး `constructor(private http: HttpClient) { }`
* async တွေအလုပ်, လုပ်ဖို့နဲ့ အခြားလိုအပ်ချက်များအရ အောက်ပါ Package နှစ်ခုကိုလည်း import လုပ်ဖို့လို..   
`import { Observable, throwError } from 'rxjs';`    
`import { catchError, retry } from 'rxjs/operators';`    

### get Method
