# 🌾 GFlow 0: Next-Gen Agricultural Computer Vision Engine

An autonomous, high-precision deep learning engine designed to detect 120 distinct plant leaf diseases and environmental stresses. **GFlow 0** focuses heavily on Egyptian strategic grain crops, fibers, legumes, and essential economic vegetables, operating as a standalone vision pipeline independent of external hardware sensors.

---

## 🚀 Key Architectural Features
- **Zero-Sensor Reliance:** High-confidence deep computer vision capable of standalone diagnostics.
- **Hierarchical Layout:** Modular 12-crop structure with exactly 10 diagnostic/health classes each.
- **National Crop Priority:** Tailored edge-case detection for Egypt's vital crops (Wheat, Rice, Cotton, and Faba Bean).
- **Advanced Augmentation Resistance:** Optimized to bypass field noise, extreme lighting conditions, and camera distortion.

---

## 📁 Dataset Architectural Tree (120 Classes)
The model's classification layer maps directly to the following nested directory structure:

### 1. Wheat (القمح) 🌾
- `Wheat___Leaf_rust` (صدأ الأوراق - البني)
- `Wheat___Stem_rust` (صدأ الساق الأسود)
- `Wheat___Stripe_rust` (الصدأ الأصفر - المخطط)
- `Wheat___Powdery_mildew` (البياض الدقيقي)
- `Wheat___Loose_smut` (التفحم السائب)
- `Wheat___Fusarium_head_blight` (لفحة السنابل - الفيوزاريوم)
- `Wheat___Septoria_blotch` (تبقع أوراق السبتوريا)
- `Wheat___Common_bunt` (التفحم المغطى والنتن)
- `Wheat___Nutrient_stress` (إجهاد نقص المغذيات والاصفرار)
- `Wheat___Healthy` (نبات سليم ومعافى)

### 2. Rice (الأرز) 🌾
- `Rice___Blast` (لفحة الأرز)
- `Rice___Brown_spot` (التبقع البني)
- `Rice___Sheath_blight` (لفحة الغمد)
- `Rice___Bacterial_leaf_blight` (لفحة الأوراق البكتيرية)
- `Rice___False_smut` (التفحم الكاذب)
- `Rice___Stem_rot` (عفن الساق)
- `Rice___Tungro_virus` (فيروس التونجرو)
- `Rice___Leaf_scald` (حرق أطراف الأوراق)
- `Rice___Salinity_stress` (إجهاد ملوحة التربة)
- `Rice___Healthy` (نبات أرز سليم ومعافى)

### 3. Cotton (القطن) ⚪🌱
- `Cotton___Bacterial_blight` (اللفحة البكتيرية - التبقع الزاوي)
- `Cotton___Alternaria_leaf_spot` (تبقع أوراق الألترناريا)
- `Cotton___Fusarium_wilt` (ذبول الفيوزاريوم في القطن)
- `Cotton___Verticillium_wilt` (ذبول الفيرتيسيليوم)
- `Cotton___Cotton_rust` (صدأ القطن)
- `Cotton___Boll_rot` (عفن اللوز الساقط)
- `Cotton___Leaf_curl_virus` (فيروس تجعد أوراق القطن)
- `Cotton___Cercospora_leaf_spot` (تبقع الأوراق السيركسبوري)
- `Cotton___Insect_damage` (إصابات حشرية - دودة اللوز والمن)
- `Cotton___Healthy` (نبات قطن سليم ومعافى)

### 4. Faba Bean (الفول البلدي) 🧆🌱
- `Faba_Bean___Chocolate_spot` (التبقع الشوكولاتي)
- `Faba_Bean___Rust` (صدأ الفول)
- `Faba_Bean___Downy_mildew` (البياض الزغبي)
- `Faba_Bean___Powdery_mildew` (البياض الدقيقي)
- `Faba_Bean___Ascochyta_blight` (لفحة الأسكوكيتا)
- `Faba_Bean___Fusarium_root_rot` (عفن الجذور الفيوزاريومي)
- `Faba_Bean___Alternaria_leaf_spot` (تبقع الأوراق الألترناري)
- `Faba_Bean___Mosaic_virus` (فيروس الموزايك)
- `Faba_Bean___Orobanche_damage` (إصابة طفيل الهالوك)
- `Faba_Bean___Healthy` (نبات فول سليم ومعافى)

### 5. Tomato (الطماطم) 🍅
- `Tomato___Bacterial_spot` (التبقع البكتيري)
- `Tomato___Early_blight` (اللفحة المبكرة)
- `Tomato___Late_blight` (اللفحة المتأخرة)
- `Tomato___Leaf_Mold` (عفن الأوراق)
- `Tomato___Septoria_leaf_spot` (تبقع أوراق السبتوريا)
- `Tomato___Spider_mites` (العنكبوت الأحمر ذو البقعتين)
- `Tomato___Yellow_Leaf_Curl` (فيروس تجعد واصفرار الأوراق)
- `Tomato___Mosaic_virus` (فيروس مبرقش الطماطم - الموزايك)
- `Tomato___Fusarium_wilt` (ذبول الفيوزاريوم والاصفرار الوعائي)
- `Tomato___Healthy` (نبات طماطم سليم ومعافى)

### 6. Potato (البطاطس) 🥔
- `Potato___Early_blight` (اللفحة المبكرة)
- `Potato___Late_blight` (اللفحة المتأخرة)
- `Potato___Common_scab` (جرب البطاطس الشائع)
- `Potato___Black_scurf` (القشرة السوداء - الريزوكتونيا)
- `Potato___Fusarium_dry_rot` (العفن الجاف - الفيوزاريوم)
- `Potato___Verticillium_wilt` (ذبول الفيرتيسيليوم)
- `Potato___Potato_virus_Y` (فيروس البطاطس Y)
- `Potato___Bacterial_wilt` (الذبول البكتيري - العفن البني)
- `Potato___Early_dying` (متلازمة الموت المبكر للبطاطس)
- `Potato___Healthy` (نبات بطاطس سليم ومعافى)

### 7. Cucumber (الخيار) 🥒
- `Cucumber___Powdery_mildew` (البياض الدقيقي)
- `Cucumber___Downy_mildew` (البياض الزغبي)
- `Cucumber___Angular_leaf_spot` (التبقع الزاوي البكتيري)
- `Cucumber___Anthracnose` (مرض الأنثراكنوز)
- `Cucumber___Target_spot` (التبقع المستهدف للقرعيات)
- `Cucumber___Mosaic_virus` (فيروس موزايك الخيار)
- `Cucumber___Scab` (جرب الخيار)
- `Cucumber___Belly_rot` (عفن الثمار السطحي)
- `Cucumber___Fusarium_wilt` (ذبول الفيوزاريوم في الخيار)
- `Cucumber___Healthy` (نبات خيار سليم ومعافى)

### 8. Corn (الذرة) 🌽
- `Corn___Gray_leaf_spot` (تبقع الأوراق الرمادي)
- `Corn___Common_rust` (الصدأ الشائع)
- `Corn___Northern_leaf_blight` (لفحة الأوراق الشمالية)
- `Corn___Southern_leaf_blight` (لفحة الأوراق الجنوبية)
- `Corn___Stewart_wilt` (ذبول ستيوارت البكتيري)
- `Corn___Smut` (تفحم الذرة)
- `Corn___Maize_dwarf_mosaic` (فيروس القزم المبرقش)
- `Corn___Eyespot` (مرض تبقع عين الطائر)
- `Corn___Goss_wilt` (ذبول جوس البكتيري)
- `Corn___Healthy` (نبات ذرة سليم ومعافى)

### 9. Citrus (الموالح / البرتقال) 🍊
- `Citrus___Citrus_greening` (اخضرار الموالح - التصمغ البكتيري)
- `Citrus___Citrus_canker` (تقرح الموالح البكتيري)
- `Citrus___Black_spot` (التبقع الأسود)
- `Citrus___Melanose` (مرض الميلانوز الفطري)
- `Citrus___Scab` (جرب الموالح)
- `Citrus___Sooty_mold` (العفن الهبابي الأسود)
- `Citrus___Phytophthora_foot_rot` (عفن طوق الجذور)
- `Citrus___Anthracnose` (أنثراكنوز الحمضيات)
- `Citrus___Tristeza_virus` (فيروس التدهور السريع - التريستيزا)
- `Citrus___Healthy` (شجرة موالح سليمة ومعافاة)

### 10. Grape (العنب) 🍇
- `Grape___Black_rot` (العفن الأسود)
- `Grape___Esca` (مرض الإسكا - الحصبة السوداء)
- `Grape___Leaf_blight` (لفحة أوراق العنب)
- `Grape___Downy_mildew` (البياض الزغبي)
- `Grape___Powdery_mildew` (البياض الدقيقي)
- `Grape___Gray_mold` (العفن الرمادي - البوتريتس)
- `Grape___Anthracnose` (أنثراكنوز العنب)
- `Grape___Pierce_disease` (مرض بيرس البكتيري)
- `Grape___Crown_gall` (التدرن التاجي - سرطان العنب)
- `Grape___Healthy` (شجرة عنب سليمة ومعافاة)

### 11. Pepper (الفلفل) 🫑
- `Pepper___Bacterial_spot` (التبقع البكتيري)
- `Pepper___Powdery_mildew` (البياض الدقيقي)
- `Pepper___Phytophthora_blight` (لفحة الفيتوفثورا)
- `Pepper___Cercospora_leaf_spot` (التبقع السيركسبوري - عين الضفدع)
- `Pepper___Mosaic_virus` (فيروس موزايك الفلفل)
- `Pepper___Anthracnose` (أنثراكنوز الفلفل والقرون)
- `Pepper___Damping_off` (موت البادرات وعفن الرقبة)
- `Pepper___Verticillium_wilt` (ذبول الفيرتيسيليوم)
- `Pepper___Spotted_wilt_virus` (فيروس الذبول المتبقع)
- `Pepper___Healthy` (نبات فلفل سليم ومعافى)

### 12. Strawberry (الفراولة) 🍓
- `Strawberry___Leaf_scorch` (حرق ولفحة أوراق الفراولة)
- `Strawberry___Leaf_spot` (تبقع الأوراق الشائع)
- `Strawberry___Powdery_mildew` (البياض الدقيقي)
- `Strawberry___Gray_mold` (العفن الرمادي على الثمار)
- `Strawberry___Anthracnose_rot` (عفن الثمار الأنثراكنوزي)
- `Strawberry___Red_stele` (مرض القلب الأحمر وجفاف الجذور)
- `Strawberry___Leaf_blight` (لفحة أوراق الفراولة الفطرية)
- `Strawberry___Angular_leaf_spot` (التبقع الزاوي البكتيري)
- `Strawberry___Leather_rot` (العفن الجلدي للثمار)
- `Strawberry___Healthy` (نبات فراولة سليم ومعافى)

---

## 🛠️ Tech Stack & Architecture
- **Core Framework:** TensorFlow 2.x / Keras
- **Base Architecture:** ResNet50V2 / Xception (Deep Fine-Tuned)
- **Input Pipeline:** Sized to $224 \times 224 \times 3$ via high-performance `tf.data` streaming API.
- **Optimization:** Adam Optimizer ($\alpha = 10^{-4}$) backed by Sparse Categorical Crossentropy.
