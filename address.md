> # address

> <html><head></head><body><p dir="auto" class="whitespace-break-spaces">وحدة <strong><code class="font-weight-400 rounded-md bg-state-ghost-hover p-1 text-sm whitespace-normal" data-testid="code-block">drupal/address</code></strong> في دروبال (Drupal) هي وحدة مساعدة تُستخدم لإدارة العناوين البريدية بشكل متقدم وموحد. تعتمد هذه الوحدة على مكتبة <strong><code class="font-weight-400 rounded-md bg-state-ghost-hover p-1 text-sm whitespace-normal" data-testid="code-block">commerceguys/addressing</code></strong> لتوفير دعم للعناوين العالمية، بما في ذلك التحقق من صحة العناوين، وتنسيقها وفقًا لمعايير كل دولة، ودعم العديد من الدول والمناطق.</p>
> <hr>
> <h2><strong>1. ما هي وحدة <code class="font-weight-400 rounded-md bg-state-ghost-hover p-1 text-sm whitespace-normal" data-testid="code-block">drupal/address</code>؟</strong></h2>
> <ul>
> <li><strong>الغرض</strong>: تسهيل إدارة العناوين البريدية في مواقع دروبال، خاصةً في المشاريع التجارية أو المواقع التي تتطلب تسجيل عناوين المستخدمين (مثل المتاجر الإلكترونية).</li>
> <li><strong>الميزات</strong>:
> <ul>
> <li><span data-question="كيف تتعامل الوحدة مع التغيرات في المعايير البريدية لدولة معينة؟" class="followup-block followup-block-hidden cursor-pointer outline-none static inline group-hover/message:[--hover-opacity:1]" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_96_" data-state="closed" tabindex="0" style="--underline-opacity: 0.4; --underline-height: 8%; --underline-saturation: 1;"><span>دعم أكثر من 250 دولة ومنطقة</span></span>.</li>
> <li>التحقق من صحة العناوين وفقًا لمعايير كل دولة.</li>
> <li>تنسيق العناوين تلقائيًا (مثل ترتيب الحقول: الشارع، المدينة، الرمز البريدي، إلخ).</li>
> <li><span data-question="ما هي الخطوات التفصيلية لربط وحدة address بوحدة Commerce لإدارة عناوين الشحن؟" class="followup-block followup-block-hidden cursor-pointer outline-none static inline group-hover/message:[--hover-opacity:1]" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_97_" data-state="closed" tabindex="0" style="--underline-opacity: 0.4; --underline-height: 8%; --underline-saturation: 1;"><span>دمج سهل مع وحدات أخرى مثل <strong>Commerce</strong> و <strong>Profile</strong></span></span>.</li>
> </ul>
> </li>
> </ul>
> <hr>
> <h2><strong>2. كيفية تثبيت الوحدة</strong></h2>
> <h3><strong>طريقة 1: باستخدام Composer</strong></h3>
> <pre><div data-testid="code-block" class="relative m-0 rounded-md border border-default bg-default whitespace-break-spaces"><div class="text-sm text-default select-text" style="display: block; overflow-x: auto; padding: 1rem; background: transparent; color: rgb(220, 220, 220);"><code class="language-bash" style="white-space: pre-wrap;"><span><span>composer require drupal/address</span></span></code></div></div></pre>
> <p dir="auto" class="whitespace-break-spaces">بعد التثبيت، قم بتفعيل الوحدة من خلال واجهة إدارة دروبال أو باستخدام Drush:</p>
> <pre><div data-testid="code-block" class="relative m-0 rounded-md border border-default bg-default whitespace-break-spaces"><div class="text-sm text-default select-text" style="display: block; overflow-x: auto; padding: 1rem; background: transparent; color: rgb(220, 220, 220);"><code class="language-bash" style="white-space: pre-wrap;"><span><span>drush en address</span></span></code></div></div></pre>
> <h3><strong>طريقة 2: يدويًا</strong></h3>
> <ul>
> <li>قم بتنزيل الوحدة من <a href="https://www.drupal.org/project/address" target="_blank" rel="nofollow noopener noreferrer external">صفحة الوحدة على Drupal.org</a>.</li>
> <li>قم برفع الملفات إلى مجلد <code class="font-weight-400 rounded-md bg-state-ghost-hover p-1 text-sm whitespace-normal" data-testid="code-block">/modules/contrib/</code> في مشروعك.</li>
> <li>قم بتفعيل الوحدة من خلال واجهة الإدارة.</li>
> </ul>
> <hr>
> <h2><strong>3. كيفية استخدام الوحدة</strong></h2>
> <h3><strong>أ. إضافة حقل عنوان إلى نوع محتوى أو كيان</strong></h3>
> <ol>
> <li>انتقل إلى <strong>Structure &gt; Content Types</strong> (أو الكيان الذي تريد إضافة الحقل إليه).</li>
> <li>اضغط على <strong>Manage Fields</strong> للكيان المختار.</li>
> <li>اضغط على <strong>Add Field</strong>.</li>
> <li>اختر <strong>Address</strong> من قائمة أنواع الحقول.</li>
> <li>قم بتسمية الحقل (مثل "العنوان البريدي").</li>
> <li>احفظ الحقل.</li>
> </ol>
> <h3><strong>ب. تكوين الحقل</strong></h3>
> <ul>
> <li>يمكنك تحديد الدول المسموح بها في الحقل من خلال إعدادات الحقل.</li>
> <li>يمكنك أيضًا تحديد الحقول الإلزامية (مثل المدينة أو الرمز البريدي).</li>
> </ul>
> <hr>
> <h2><strong>4. استخدام الوحدة في الكود (PHP)</strong></h2>
> <h3><strong>أ. استرجاع بيانات العنوان</strong></h3>
> <pre><div data-testid="code-block" class="relative m-0 rounded-md border border-default bg-default whitespace-break-spaces"><div class="text-sm text-default select-text" style="display: block; overflow-x: auto; padding: 1rem; background: transparent; color: rgb(220, 220, 220);"><code class="language-php" style="white-space: pre-wrap;"><span><span style="color: rgb(189, 99, 197);">$entity</span><span> = \Drupal::entityTypeManager()-&gt;getStorage(</span><span style="color: rgb(214, 157, 133);">'node'</span><span>)-&gt;load(</span><span style="color: rgb(189, 99, 197);">$nid</span><span>);
> </span></span><span><span></span><span style="color: rgb(189, 99, 197);">$address_field</span><span> = </span><span style="color: rgb(189, 99, 197);">$entity</span><span>-&gt;get(</span><span style="color: rgb(214, 157, 133);">'field_address'</span><span>)-&gt;first();
> </span></span><span><span></span><span style="color: rgb(189, 99, 197);">$address</span><span> = </span><span style="color: rgb(189, 99, 197);">$address_field</span><span>-&gt;getValue();
> </span></span><span>
> </span><span><span></span><span style="color: rgb(87, 166, 74); font-style: italic;">// مثال على استخراج بيانات العنوان</span><span>
> </span></span><span><span></span><span style="color: rgb(189, 99, 197);">$country_code</span><span> = </span><span style="color: rgb(189, 99, 197);">$address</span><span>[</span><span style="color: rgb(214, 157, 133);">'country_code'</span><span>];
> </span></span><span><span></span><span style="color: rgb(189, 99, 197);">$locality</span><span> = </span><span style="color: rgb(189, 99, 197);">$address</span><span>[</span><span style="color: rgb(214, 157, 133);">'locality'</span><span>]; </span><span style="color: rgb(87, 166, 74); font-style: italic;">// المدينة</span><span>
> </span></span><span><span></span><span style="color: rgb(189, 99, 197);">$postal_code</span><span> = </span><span style="color: rgb(189, 99, 197);">$address</span><span>[</span><span style="color: rgb(214, 157, 133);">'postal_code'</span><span>]; </span><span style="color: rgb(87, 166, 74); font-style: italic;">// الرمز البريدي</span></span></code></div></div></pre>
> <h3><strong>ب. حفظ عنوان جديد</strong></h3>
> <pre><div data-testid="code-block" class="relative m-0 rounded-md border border-default bg-default whitespace-break-spaces"><div class="text-sm text-default select-text" style="display: block; overflow-x: auto; padding: 1rem; background: transparent; color: rgb(220, 220, 220);"><code class="language-php" style="white-space: pre-wrap;"><span><span style="color: rgb(189, 99, 197);">$entity</span><span>-&gt;set(</span><span style="color: rgb(214, 157, 133);">'field_address'</span><span>, [
> </span></span><span><span>  </span><span style="color: rgb(214, 157, 133);">'country_code'</span><span> =&gt; </span><span style="color: rgb(214, 157, 133);">'SA'</span><span>, </span><span style="color: rgb(87, 166, 74); font-style: italic;">// رمز الدولة (مثل السعودية)</span><span>
> </span></span><span><span>  </span><span style="color: rgb(214, 157, 133);">'locality'</span><span> =&gt; </span><span style="color: rgb(214, 157, 133);">'الرياض'</span><span>,
> </span></span><span><span>  </span><span style="color: rgb(214, 157, 133);">'postal_code'</span><span> =&gt; </span><span style="color: rgb(214, 157, 133);">'12345'</span><span>,
> </span></span><span><span>  </span><span style="color: rgb(214, 157, 133);">'address_line1'</span><span> =&gt; </span><span style="color: rgb(214, 157, 133);">'شارع الملك فهد'</span><span>,
> </span></span><span>]);
> </span><span><span></span><span style="color: rgb(189, 99, 197);">$entity</span><span>-&gt;save();</span></span></code></div></div></pre>
> <hr>
> <h2><strong>5. دمج الوحدة مع وحدات أخرى</strong></h2>
> <h3><strong>أ. مع وحدة Commerce</strong></h3>
> <ul>
> <li>تُستخدم وحدة <code class="font-weight-400 rounded-md bg-state-ghost-hover p-1 text-sm whitespace-normal" data-testid="code-block">address</code> في متاجر دروبال لإدارة عناوين الشحن والفواتير.</li>
> <li>يمكن ربطها بحقول الشحن في عملية الدفع.</li>
> </ul>
> <h3><strong>ب. مع وحدة Profile</strong></h3>
> <ul>
> <li>تُستخدم لإضافة عناوين إلى ملفات المستخدمين الشخصية.</li>
> </ul>
> <hr>
> <h2><strong>6. تخصيص الوحدة</strong></h2>
> <h3><strong>أ. <span data-question="كيف يمكن إضافة دولة جديدة غير مدعومة افتراضيًا في الوحدة؟" class="followup-block followup-block-hidden cursor-pointer outline-none static inline group-hover/message:[--hover-opacity:1]" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_98_" data-state="closed" tabindex="0" style="--underline-opacity: 0.4; --underline-height: 8%; --underline-saturation: 1;"><span>تعديل قوائم الدول والمناطق</span></span></strong></h3>
> <ul>
> <li>يمكنك تعديل قوائم الدول والمناطق من خلال ملفات التكوين (<code class="font-weight-400 rounded-md bg-state-ghost-hover p-1 text-sm whitespace-normal" data-testid="code-block">config/install</code>).</li>
> <li>مثال: إضافة مناطق جديدة لدولة معينة.</li>
> </ul>
> <h3><strong>ب. <span data-question="ما هي أفضل الممارسات لتخصيص ملف address.html.twig دون التأثير على التحديثات المستقبلية؟" class="followup-block followup-block-hidden cursor-pointer outline-none static inline group-hover/message:[--hover-opacity:1]" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_99_" data-state="closed" tabindex="0" style="--underline-opacity: 0.4; --underline-height: 8%; --underline-saturation: 1;"><span>تعديل قالب العرض</span></span></strong></h3>
> <ul>
> <li>يمكنك تخصيص كيفية عرض العنوان في الواجهة باستخدام <strong>Twig</strong>.</li>
> <li>مثال: تعديل ملف <code class="font-weight-400 rounded-md bg-state-ghost-hover p-1 text-sm whitespace-normal" data-testid="code-block">address.html.twig</code> في قالبك.</li>
> </ul>
> <hr>
> <h2><strong>7. أمثلة عملية</strong></h2>
> <h3><strong>مثال 1: إنشاء نموذج عنوان مخصص</strong></h3>
> <pre><div data-testid="code-block" class="relative m-0 rounded-md border border-default bg-default whitespace-break-spaces"><div class="text-sm text-default select-text" style="display: block; overflow-x: auto; padding: 1rem; background: transparent; color: rgb(220, 220, 220);"><code class="language-php" style="white-space: pre-wrap;"><span><span style="color: rgb(86, 156, 214);">use</span><span> </span><span style="color: rgb(220, 220, 220);">Drupal</span><span>\</span><span style="color: rgb(220, 220, 220);">address</span><span>\</span><span style="color: rgb(220, 220, 220);">Plugin</span><span>\</span><span style="color: rgb(220, 220, 220);">Field</span><span>\</span><span style="color: rgb(220, 220, 220);">FieldType</span><span>\</span><span style="color: rgb(220, 220, 220);">AddressItem</span><span>;
> </span></span><span>
> </span><span><span></span><span style="color: rgb(189, 99, 197);">$form</span><span>[</span><span style="color: rgb(214, 157, 133);">'address'</span><span>] = [
> </span></span><span><span>  </span><span style="color: rgb(214, 157, 133);">'#type'</span><span> =&gt; </span><span style="color: rgb(214, 157, 133);">'address'</span><span>,
> </span></span><span><span>  </span><span style="color: rgb(214, 157, 133);">'#default_value'</span><span> =&gt; AddressItem::create([
> </span></span><span><span>    </span><span style="color: rgb(214, 157, 133);">'country_code'</span><span> =&gt; </span><span style="color: rgb(214, 157, 133);">'EG'</span><span>, </span><span style="color: rgb(87, 166, 74); font-style: italic;">// مصر</span><span>
> </span></span><span><span>    </span><span style="color: rgb(214, 157, 133);">'locality'</span><span> =&gt; </span><span style="color: rgb(214, 157, 133);">'القاهرة'</span><span>,
> </span></span><span><span>    </span><span style="color: rgb(214, 157, 133);">'postal_code'</span><span> =&gt; </span><span style="color: rgb(214, 157, 133);">'11511'</span><span>,
> </span></span><span>  ]),
> </span><span>];</span></code></div></div></pre>
> <h3><strong><span data-question="ما هي الخطوات اللازمة لإضافة قواعد تحقق مخصصة لعناوين دول معينة؟" class="followup-block followup-block-hidden cursor-pointer outline-none static inline group-hover/message:[--hover-opacity:1]" type="button" aria-haspopup="dialog" aria-expanded="false" aria-controls="radix-_r_9a_" data-state="closed" tabindex="0" style="--underline-opacity: 0.4; --underline-height: 8%; --underline-saturation: 1;"><span>مثال 2: التحقق من صحة العنوان</span></span></strong></h3>
> <pre><div data-testid="code-block" class="relative m-0 rounded-md border border-default bg-default whitespace-break-spaces"><div class="text-sm text-default select-text" style="display: block; overflow-x: auto; padding: 1rem; background: transparent; color: rgb(220, 220, 220);"><code class="language-php" style="white-space: pre-wrap;"><span><span style="color: rgb(86, 156, 214);">use</span><span> </span><span style="color: rgb(220, 220, 220);">Drupal</span><span>\</span><span style="color: rgb(220, 220, 220);">address</span><span>\</span><span style="color: rgb(220, 220, 220);">AddressInterface</span><span>;
> </span></span><span>
> </span><span><span></span><span style="color: rgb(189, 99, 197);">$address</span><span> = \Drupal::service(</span><span style="color: rgb(214, 157, 133);">'address.address_format_repository'</span><span>)-&gt;get(</span><span style="color: rgb(214, 157, 133);">'EG'</span><span>);
> </span></span><span><span></span><span style="color: rgb(189, 99, 197);">$formatted_address</span><span> = </span><span style="color: rgb(189, 99, 197);">$address</span><span>-&gt;format(</span><span style="color: rgb(189, 99, 197);">$address_data</span><span>);</span></span></code></div></div></pre>
> <hr>
> <h2><strong>8. مشاكل شائعة وحلولها</strong></h2>
> <div>
> المشكلة | الحل
> -- | --
> لا تظهر قائمة الدول | تأكد من تثبيت المكتبة commerceguys/addressing.
> خطأ في حفظ العنوان | تحقق من أن رمز الدولة (country_code) صحيح.
> الحقول غير مرئية | تأكد من تفعيل الحقل في إعدادات العرض (Manage Display).

> </div>
> <hr>
> <h2><strong>9. روابط مفيدة</strong></h2>
> <ul>
> <li><a href="https://www.drupal.org/docs/8/modules/address" target="_blank" rel="nofollow noopener noreferrer external">وثائق الوحدة الرسمية</a></li>
> <li><a href="https://github.com/drupal/address" target="_blank" rel="nofollow noopener noreferrer external">مستودع الوحدة على GitHub</a></li>
> <li><a href="https://github.com/commerceguys/addressing" target="_blank" rel="nofollow noopener noreferrer external">مكتبة commerceguys/addressing</a></li>
> </ul>
> <hr>
> <p dir="auto" class="whitespace-break-spaces">هل لديك أي أسئلة محددة حول استخدام هذه الوحدة في مشروعك؟ أو هل تريد شرحًا أكثر تفصيلاً حول جزء معين؟</p></body></html>وحدة **`drupal/address`** في دروبال (Drupal) هي وحدة مساعدة تُستخدم لإدارة العناوين البريدية بشكل متقدم وموحد. تعتمد هذه الوحدة على مكتبة **`commerceguys/addressing`** لتوفير دعم للعناوين العالمية، بما في ذلك التحقق من صحة العناوين، وتنسيقها وفقًا لمعايير كل دولة، ودعم العديد من الدول والمناطق.

> ---

> ## **1. ما هي وحدة `drupal/address`؟**
> - **الغرض**: تسهيل إدارة العناوين البريدية في مواقع دروبال، خاصةً في المشاريع التجارية أو المواقع التي تتطلب تسجيل عناوين المستخدمين (مثل المتاجر الإلكترونية).
> - **الميزات**:
>   - دعم أكثر من 250 دولة ومنطقة.
>   - التحقق من صحة العناوين وفقًا لمعايير كل دولة.
>   - تنسيق العناوين تلقائيًا (مثل ترتيب الحقول: الشارع، المدينة، الرمز البريدي، إلخ).
>   - دمج سهل مع وحدات أخرى مثل **Commerce** و **Profile**.

> ---

> ## **2. كيفية تثبيت الوحدة**
> ### **طريقة 1: باستخدام Composer**
> ```bash
> composer require drupal/address
> ```
> بعد التثبيت، قم بتفعيل الوحدة من خلال واجهة إدارة دروبال أو باستخدام Drush:
> ```bash
> drush en address
> ```

> ### **طريقة 2: يدويًا**
> - قم بتنزيل الوحدة من [[صفحة الوحدة على Drupal.org](https://www.drupal.org/project/address)](https://www.drupal.org/project/address).
> - قم برفع الملفات إلى مجلد `/modules/contrib/` في مشروعك.
> - قم بتفعيل الوحدة من خلال واجهة الإدارة.

> ---

> ## **3. كيفية استخدام الوحدة**
> ### **أ. إضافة حقل عنوان إلى نوع محتوى أو كيان**
> 1. انتقل إلى **Structure > Content Types** (أو الكيان الذي تريد إضافة الحقل إليه).
> 2. اضغط على **Manage Fields** للكيان المختار.
> 3. اضغط على **Add Field**.
> 4. اختر **Address** من قائمة أنواع الحقول.
> 5. قم بتسمية الحقل (مثل "العنوان البريدي").
> 6. احفظ الحقل.

> ### **ب. تكوين الحقل**
> - يمكنك تحديد الدول المسموح بها في الحقل من خلال إعدادات الحقل.
> - يمكنك أيضًا تحديد الحقول الإلزامية (مثل المدينة أو الرمز البريدي).

> ---

> ## **4. استخدام الوحدة في الكود (PHP)**
> ### **أ. استرجاع بيانات العنوان**
> ```php
> $entity = \Drupal::entityTypeManager()->getStorage('node')->load($nid);
> $address_field = $entity->get('field_address')->first();
> $address = $address_field->getValue();

> // مثال على استخراج بيانات العنوان
> $country_code = $address['country_code'];
> $locality = $address['locality']; // المدينة
> $postal_code = $address['postal_code']; // الرمز البريدي
> ```

> ### **ب. حفظ عنوان جديد**
> ```php
> $entity->set('field_address', [
>   'country_code' => 'SA', // رمز الدولة (مثل السعودية)
>   'locality' => 'الرياض',
>   'postal_code' => '12345',
>   'address_line1' => 'شارع الملك فهد',
> ]);
> $entity->save();
> ```

> ---

> ## **5. دمج الوحدة مع وحدات أخرى**
> ### **أ. مع وحدة Commerce**
> - تُستخدم وحدة `address` في متاجر دروبال لإدارة عناوين الشحن والفواتير.
> - يمكن ربطها بحقول الشحن في عملية الدفع.

> ### **ب. مع وحدة Profile**
> - تُستخدم لإضافة عناوين إلى ملفات المستخدمين الشخصية.

> ---

> ## **6. تخصيص الوحدة**
> ### **أ. تعديل قوائم الدول والمناطق**
> - يمكنك تعديل قوائم الدول والمناطق من خلال ملفات التكوين (`config/install`).
> - مثال: إضافة مناطق جديدة لدولة معينة.

> ### **ب. تعديل قالب العرض**
> - يمكنك تخصيص كيفية عرض العنوان في الواجهة باستخدام **Twig**.
> - مثال: تعديل ملف `address.html.twig` في قالبك.

> ---

> ## **7. أمثلة عملية**
> ### **مثال 1: إنشاء نموذج عنوان مخصص**
> ```php
> use Drupal\address\Plugin\Field\FieldType\AddressItem;

> $form['address'] = [
>   '#type' => 'address',
>   '#default_value' => AddressItem::create([
>     'country_code' => 'EG', // مصر
>     'locality' => 'القاهرة',
>     'postal_code' => '11511',
>   ]),
> ];
> ```

> ### **مثال 2: التحقق من صحة العنوان**
> ```php
> use Drupal\address\AddressInterface;

> $address = \Drupal::service('address.address_format_repository')->get('EG');
> $formatted_address = $address->format($address_data);
> ```

> ---

> ## **8. مشاكل شائعة وحلولها**
> | المشكلة | الحل |
> |----------|------|
> | لا تظهر قائمة الدول | تأكد من تثبيت المكتبة `commerceguys/addressing`. |
> | خطأ في حفظ العنوان | تحقق من أن رمز الدولة (`country_code`) صحيح. |
> | الحقول غير مرئية | تأكد من تفعيل الحقل في إعدادات العرض (`Manage Display`). |

> ---

> ## **9. روابط مفيدة**
> - [[وثائق الوحدة الرسمية](https://www.drupal.org/docs/8/modules/address)](https://www.drupal.org/docs/8/modules/address)
> - [[مستودع الوحدة على GitHub](https://github.com/drupal/address)](https://github.com/drupal/address)
> - [[مكتبة commerceguys/addressing](https://github.com/commerceguys/addressing)](https://github.com/commerceguys/addressing)

> ---



> ***
