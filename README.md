# 🌾 GFlow 0: Next-Gen Agricultural Computer Vision Engine
An autonomous, high-precision deep learning model designed to detect 120+ plant leaf diseases with a specific focus on Egyptian strategic grain crops, fibers, and essential vegetables, independent of external hardware sensors.

## 🚀 Key Features
- **Hierarchical Detection:** Deep mapping covering 12 Crops with 10 Distinct Disease/Stress classes each.
- **National Focus:** Specialized diagnostics for Egypt's vital crops (Wheat, Rice, and Cotton).
- **Zero-Sensor Reliance:** Standalone high-confidence Computer Vision pipeline using deep fine-tuning.

---

## 📁 Dataset Architectural Tree
The model operates on a nested tree layout to guarantee absolute scannability and modularity:

### 1. Wheat (القمح) 🌾
- `Wheat___Leaf_rust` (صدأ الأوراق)
- `Wheat___Stem_rust` (صدأ الساق)
- `Wheat___Stripe_rust` (الصدأ الأصفر)
- `Wheat___Powdery_mildew` (البياض الدقيقي)
- `Wheat___Loose_smut` (التفحم السائب)
- `Wheat___Fusarium_head_blight` (لفحة السنابل)
- `Wheat___Septoria_blotch` (تبقع السبتوريا)
- `Wheat___Common_bunt` (التفحم المغطى)
- `Wheat___Nutrient_stress` (نقص المغذيات)
- `Wheat___Healthy` (سليم)

### 2. Rice (الأرز) 🌾
- `Rice___Blast` (لفحة الأرز)
- `Rice___Brown_spot` (التبقع البني)
- `Rice___Sheath_blight` (لفحة الغمد)
- `Rice___Bacterial_leaf_blight` (لفحة الأوراق البكتيرية)
- `Rice___False_smut` (التفحم الكاذب)
- `Rice___Stem_rot` (عفن الساق)
- `Rice___Tungro_virus` (فيروس التونجرو)
- `Rice___Leaf_scald` (حرق الأوراق)
- `Rice___Salinity_stress` (إجهاد الملوحة)
- `Rice___Healthy` (سليم)

### 3. Cotton (القطن) ⚪🌱
- `Cotton___Bacterial_blight` (اللفحة البكتيرية)
- `Cotton___Alternaria_leaf_spot` (تبقع الألترناريا)
- `Cotton___Fusarium_wilt` (ذبول الفيوزاريوم)
- `Cotton___Verticillium_wilt` (ذبول الفيرتيسيليوم)
- `Cotton___Cotton_rust` (صدأ القطن)
- `Cotton___Boll_rot` (عفن اللوز)
- `Cotton___Leaf_curl_virus` (فيروس تجعد الأوراق)
- `Cotton___Cercospora_leaf_spot` (تبقع السيركسبوري)
- `Cotton___Insect_damage` (إصابة حشرية)
- `Cotton___Healthy` (سليم)

*(The project tree continues to include Faba Bean, Tomato, Potato, Cucumber, Corn, Citrus, Grape, Pepper, and Strawberry up to 120 classes).*