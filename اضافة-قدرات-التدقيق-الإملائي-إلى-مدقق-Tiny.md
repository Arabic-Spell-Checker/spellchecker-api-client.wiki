<div dir="rtl">

# اضافة قدرات التدقيق الإملائي إلى مدقق Tiny



السلام عليكم

سننظر اليوم إلى كيفية ربط واجهة API الخاصة بالمدقق الإملائي بمحرر Tiny لتمكين قدرات التدقيق الإملائي في هذا المحرر. وسنركز هنا على النسخة المجانية من المحرر لاحتوائها على النسخة المبسطة من اضافة التدقيق الإملائي.

نبدأ من إعداد المحرر نفسه، حيث يحتاج محرر Tiny إلى تسجيل مجاني من أجل الحصول إلى مفتاح API ولذلك يجب التسجيل والحصول على المفتاح المطلوب. في الوقت الحالي سنتجاوز شرح هذه الخطوة.

بعد الحصول على مفتاح الـ API نبدأ بالعمل.

## تحضير رأس الصفحة

نُدرج السكربت المطلوب في رأس الصفحة كالعادة:



`<script src="https://cdn.tiny.cloud/1/<api key here>/tinymce/5/tinymce.min.js" referrerpolicy="origin"></script>`



طبعاً نُدرج مفتاح الـ API في المكان الصحيح.

الخطوة التالية هي إنشاء instance من المحرر بالخيارات المطلوبة، كما يلي:

<div dir="ltr">

```html
<script>  
  tinymce.init({
      selector:'textarea', // selector for the DOM element
      plugins: "spellchecker, directionality", // enabling RTL and spell check plugins
      menubar: "", // no menu bar
      toolbar: "undo redo | bold italic | alignleft aligncenter alignright | spellchecker | rtl ltr", // setup toolbar with necessary buttons
      spellchecker_language: 'ar', // define langauge, AR in our case
      spellchecker_languages: 'Arabic=ar', // define a set of supported languages
      spellchecker_callback: function (method, text, success, failure) {
          if (method === 'spellcheck') {
          $.ajax({
              url: 'https://api.arabicspellchecker.com/spellcheck',
              type: 'POST',
              data: JSON.stringify({"text": text.match(this.getWordCharPattern()).join(" ")}),
              contentType: 'application/json; charset=utf-8',
              dataType: 'json',
              headers : {"token": "OfaUFFcyjIQObEPSkl7sxCroM1uvrOO2"},
              async: true,
              success: function(result) {
                  success({"words": result});
              },
              error: function (data, error, xhr) {
                    failure("Spellcheck error:" + xhr.status);
              }
          })
          } else {
            failure('Unsupported spellcheck method');
          }
        }
});
</script>
```

</div>


## تفصيل التابع callback في الخاصية `spellchecker_callback`

في حالة المحرر Tiny توفر واجهة API الخاصة به توابع تقوم بإرسال طلب التدقيق إلى أي سيرفر، إلا أن أي من هذه التوابع لا يلبي حاجتنا وذلك لحاجة API المدقق لـ token في رأس طلب الـ Ajax يحتوي أيضاً على مفتاح API خاص بالمدقق.

لذا يجب علينا استخدام الخاصية `spellchecker_callback`  وفيها نستخدم تابع ajax الخاص بـ jQuery من أجل إرسال الطلب إلى سيرفر المدقق مع مفتاح الـ API المطلوب.

أخيراً يحتاج محرر Tiny إلى بعض الموائمة لنتيجة التدقيق وهو ما يحصل في تابع callback النجاح حيث نُسند القيمة الراجعة إلى كائن جيسون يحتوي خاصية واحدة بإسم `words`.



أتمنى أن تكون هذه المقالة مفيدة وإلى لقاء آخر.

</div>