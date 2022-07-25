Model Driving Form သုံးရတာက Validation တွေ လုပ်လို့ လွယ်လို့ အဓိက သုံး... Validation လုပ်ဖို့မလိုရင် Template Driving Form ကို အသုံးပြုနိုင်...

### Initial Setup
* app.module.ts ထဲမှာ ReactiveFormModule ကို import လုပ်
* app.module.ts ထဲက @NgModule >> imports ထဲမှာလည်း ReactiveFormModule ကိုထည့်ပေး
* Form သုံးမယ့် component.ts ထဲမှာ `@angular/forms` ထဲက အောက်ပါ Class တွေကို Import လုပ်   
`import { FormGroup, FormControl, Validator } from '@angular/forms';`


### Form Usage
In component.ts 
```js
  form: any;

  constructor() { }

  ngOnInit(): void {
    this.form = new FormGroup({
      uname: new FormControl(),
      passwd: new FormControl(),
      sub : new FormControl()
    });
  }
```
In component.html
* အပေါ်မှာပေးခဲ့တဲ့ FormControl name တွေကို html မှာ သတ်မှတ်ပေးဖို့လိုတယ်။
```html
<input type="password" class="form-control" name="password" formControlName="passwd">
```
