# 🗺️ خارطة طريق مشروع Laravel كامل
## من الصفر حتى الإنتاج — Checklist شاملة

> **الهدف:** بناء مشروع Laravel احترافي تغطي فيه كل العمليات الأساسية + المتقدمة، وتتأكد أنك قادر تعمله كامل لحالك.

---

## ✅ المرحلة 1: إعداد البيئة والمشروع

- [ ] تثبيت Laravel جديد (`composer create-project laravel/laravel project-name`)
- [ ] إعداد ملف `.env` (DB_CONNECTION, DB_DATABASE, APP_URL, APP_KEY)
- [ ] إنشاء قاعدة البيانات فارغة
- [ ] تشغيل Migration الأولي (`php artisan migrate`)
- [ ] تثبيت Laravel Debugbar (للتطوير)
- [ ] تثبيت Laravel IDE Helper (للـ Autocomplete في VS Code)
- [ ] تفعيل Git وعمل Commit أولي

---

## ✅ المرحلة 2: تصميم قاعدة البيانات (Database Design)

### 2.1 تحديد الكيانات (Entities)
- [ ] رسم ERD (Entity Relationship Diagram) على ورقة أو dbdiagram.io
- [ ] تحديد الجداول الرئيسية (Users, Posts, Categories, Comments, Tags, ...)
- [ ] تحديد العلاقات (One-to-One, One-to-Many, Many-to-Many, Polymorphic)

### 2.2 إنشاء Migrations
- [ ] إنشاء Migration لكل جدول (`php artisan make:migration create_XXX_table`)
- [ ] تعريف الأعمدة (types, defaults, nullable, indexes, foreign keys)
- [ ] إضافة `softDeletes()` للجداول المهمة
- [ ] إضافة `timestamps()` لكل جدول
- [ ] تشغيل Migrations (`php artisan migrate:fresh --seed`)

### 2.3 إنشاء Models
- [ ] إنشاء Model لكل كيان (`php artisan make:model XXX`)
- [ ] تعريف `$fillable` أو `$guarded`
- [ ] تعريف العلاقات (`hasOne`, `hasMany`, `belongsTo`, `belongsToMany`, `morphTo`, ...)
- [ ] تعريف Accessors & Mutators (للتنسيق التلقائي)
- [ ] تعريف Scopes (Local & Global)
- [ ] تعريف Casting (`$casts`) للتواريخ والـ Enums

### 2.4 Seeders & Factories
- [ ] إنشاء Factory لكل Model (`php artisan make:factory XXXFactory`)
- [ ] إنشاء Seeder رئيسي (`php artisan make:seeder DatabaseSeeder`)
- [ ] ملء Seeder ببيانات وهمية واقعية (Faker)
- [ ] تشغيل Seeders (`php artisan db:seed`)

---

## ✅ المرحلة 3: المصادقة والتسجيل (Authentication)

### 3.1 تثبيت Sanctum (لـ API) أو Breeze/Fortify (لـ Web)
- [ ] `composer require laravel/sanctum`
- [ ] `php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"`
- [ ] إضافة `HasApiTokens` في Model `User`
- [ ] تشغيل migrate لـ `personal_access_tokens`

### 3.2 Auth Controllers
- [ ] `RegisterController` → تسجيل مستخدم جديد
- [ ] `LoginController` → تسجيل دخول + إصدار Token
- [ ] `LogoutController` → إلغاء Token
- [ ] `ProfileController` → جلب/تحديث بيانات المستخدم
- [ ] `PasswordResetController` → نسيت كلمة المرور

### 3.3 Form Requests للتحقق
- [ ] `RegisterRequest` (name, email, password, password_confirmation)
- [ ] `LoginRequest` (email, password)
- [ ] `UpdateProfileRequest`
- [ ] `ResetPasswordRequest`

### 3.4 Rate Limiting
- [ ] تحديد محاولات تسجيل الدخول (5 محاولات في الدقيقة)
- [ ] تحديد محاولات التسجيل
- [ ] رسائل خطأ مخصصة للـ Rate Limit

---

## ✅ المرحلة 4: الـ CRUD الأساسي

### 4.1 Controllers
- [ ] إنشاء Resource Controller (`php artisan make:controller Api/V1/PostController --api`)
- [ ] Methods: `index`, `show`, `store`, `update`, `destroy`
- [ ] استخدام `__construct` لحقن الـ Service/Repository (اختياري)

### 4.2 Form Requests (Validation)
- [ ] `StorePostRequest` (rules, messages, authorize)
- [ ] `UpdatePostRequest` (rules, sometimes, nullable)
- [ ] Validation على relationships (exists:categories,id)
- [ ] Custom Validation Rules (مثلاً: unique slug)

### 4.3 API Resources
- [ ] إنشاء Resource (`php artisan make:resource PostResource`)
- [ ] تنسيق الـ JSON (data wrapping, relations, metadata)
- [ ] Resource Collection (`PostCollection`) للـ Pagination
- [ ] Conditional Fields (whenLoaded, when)

### 4.4 Routes
- [ ] Group Routes بـ `prefix('api/v1')`
- [ ] Group Routes بـ `middleware('auth:sanctum')`
- [ ] Resource Routes (`Route::apiResource('posts', ...)`)
- [ ] Named Routes

---

## ✅ المرحلة 5: الصلاحيات والأدوار (Authorization)

### 5.1 تثبيت Spatie Laravel Permission
- [ ] `composer require spatie/laravel-permission`
- [ ] `php artisan vendor:publish --provider="Spatie\Permission\PermissionServiceProvider"`
- [ ] تشغيل Migration الخاصة بالـ Permission
- [ ] إضافة `HasRoles` في Model `User`

### 5.2 إنشاء Roles & Permissions
- [ ] إنشاء Roles: `super-admin`, `admin`, `editor`, `user`
- [ ] إنشاء Permissions: `view posts`, `create posts`, `edit posts`, `delete posts`, ...
- [ ] ربط Permissions بـ Roles في Seeder
- [ ] إعطاء كل Permissions لـ `super-admin`

### 5.3 Policies
- [ ] إنشاء Policy (`php artisan make:policy PostPolicy --model=Post`)
- [ ] Methods: `viewAny`, `view`, `create`, `update`, `delete`, `restore`, `forceDelete`
- [ ] ربط Policy بالـ Model في `AuthServiceProvider` (أو تلقائياً)
- [ ] استخدام `$this->authorize('update', $post)` في Controller
- [ ] استخدام `authorizeResource()` في `__construct`

### 5.4 Gates (للصلاحيات العامة)
- [ ] تعريف Gates في `AuthServiceProvider::boot()`
- [ ] `Gate::define('access-dashboard', ...)`
- [ ] استخدام `Gate::allows('access-dashboard')`

### 5.5 Middleware للـ Roles
- [ ] إنشاء Middleware `RoleMiddleware` (`php artisan make:middleware RoleMiddleware`)
- [ ] تسجيل Middleware في `bootstrap/app.php` (Laravel 11) أو `Kernel.php`
- [ ] استخدام `->middleware('role:admin')`
- [ ] إنشاء Middleware `PermissionMiddleware` للـ Permissions

### 5.6 Blade / API Authorization
- [ ] `@can('update', $post)` في Blade
- [ ] `abort_if(Gate::denies('update', $post), 403)` في API
- [ ] `auth()->user()->can('delete posts')`
- [ ] `auth()->user()->hasRole('admin')`

---

## ✅ المرحلة 6: العلاقات المتقدمة

- [ ] Many-to-Many مع Pivot Table (Tags ↔ Posts)
- [ ] Polymorphic Relations (Comments على Posts و Videos)
- [ ] Polymorphic Many-to-Many (Tags على Posts و Videos)
- [ ] Eager Loading (`with()`, `load()`) لتجنب N+1
- [ ] Lazy Loading Protection (`Model::preventLazyLoading()`)
- [ ] Accessor للعلاقة المحسوبة (`getCommentsCountAttribute`)

---

## ✅ المرحلة 7: ميزات متقدمة

### 7.1 File Uploads
- [ ] Upload Images/Documents
- [ ] Validation (mimes, max size)
- [ ] Storage Disk (local/public/s3)
- [ ] File URL / Temporary URL

### 7.2 Notifications
- [ ] Database Notifications
- [ ] Mail Notifications
- [ ] Queue Notifications

### 7.3 Queues & Jobs
- [ ] إنشاء Job (`php artisan make:job SendEmailJob`)
- [ ] Dispatch Job (`dispatch(new SendEmailJob($user))`)
- [ ] تشغيل Queue Worker (`php artisan queue:work`)
- [ ] Failed Jobs Table

### 7.4 Events & Listeners
- [ ] إنشاء Event (`php artisan make:event PostCreated`)
- [ ] إنشاء Listener (`php artisan make:listener SendNotificationToAdmin`)
- [ ] ربطهم في `EventServiceProvider`
- [ ] `event(new PostCreated($post))`

### 7.5 Caching
- [ ] Cache Tags (`Cache::tags(['posts'])->remember(...)`)
- [ ] Cache Forget على Update/Delete
- [ ] Route Caching (`php artisan route:cache`)

### 7.6 Localization (i18n)
- [ ] ملفات اللغة (`lang/ar/messages.php`)
- [ ] `__('messages.welcome')`
- [ ] Middleware لتبديل اللغة (`App::setLocale($locale)`)

---

## ✅ المرحلة 8: الاختبارات (Testing)

### 8.1 Feature Tests
- [ ] `php artisan make:test AuthTest`
- [ ] تسجيل دخول وخروج
- [ ] CRUD كامل مع التوكن
- [ ] Policy Tests (مستخدم عادي ما يقدر يحذف)

### 8.2 Unit Tests
- [ ] `php artisan make:test PostServiceTest --unit`
- [ ] اختبار دوال المساعدة
- [ ] اختبار Validation Rules

### 8.3 Database Testing
- [ ] `RefreshDatabase` trait
- [ ] Factories في الاختبارات
- [ ] Assert Database Has/Missing

---

## ✅ المرحلة 9: التوثيق والأمان

### 9.1 API Documentation
- [ ] تثبيت Scribe (`composer require knuckleswtf/scribe`)
- [ ] تعليقات DocBlock على كل Endpoint
- [ ] توليد HTML Documentation

### 9.2 Security
- [ ] CORS Configuration
- [ ] XSS Protection (escaped output)
- [ ] SQL Injection Protection (Eloquent/Query Builder)
- [ ] CSRF Tokens (لـ Web)
- [ ] Password Hashing (bcrypt)
- [ ] HTTPS Enforcement (`APP_URL` + Middleware)

---

## ✅ المرحلة 10: النشر والإنتاج (Deployment)

- [ ] `composer install --optimize-autoloader --no-dev`
- [ ] `php artisan config:cache`
- [ ] `php artisan route:cache`
- [ ] `php artisan view:cache`
- [ ] `php artisan migrate --force`
- [ ] إعداد Supervisor للـ Queue Workers
- [ ] إعداد Cron Job للـ Scheduler (`* * * * * cd /path && php artisan schedule:run`)
- [ ] إعداد Nginx/Apache
- [ ] إعداد SSL Certificate (Let's Encrypt)
- [ ] إعداد Log Rotation
- [ ] إعداد Backups (Database + Files)

---

## 🎯 تمارين تأكيدية (افعلها لحالك)

> **لا تنظر للحلول إلا بعد محاولة 30 دقيقة**

1. [ ] أنشئ Migration لجدول `products` مع relations لـ `categories` و `users`
2. [ ] اكتب Factory تولد 100 منتج وهمي
3. [ ] اكتب Policy تمنع المستخدم من تعديل منتج غيره
4. [ ] اكتب Middleware يسمح فقط لـ `admin` بدخول route معين
5. [ ] اكتب Form Request يتحقق من صحة بيانات المنتج (name, price, category_id)
6. [ ] اكتب Resource يخفي `user_id` عن الـ response إذا المستخدم مش admin
7. [ ] اكتب Seeder يعطي 3 Roles مع 5 Permissions لكل واحد
8. [ ] اكتب Feature Test يتأكد أن User عادي ما يقدر يحذف منتج غيره
9. [ ] اكتب Job يرسل إيميل لما يُنشأ منتج جديد
10. [ ] اكتب Event + Listener لنفس العملية

---

## 📌 نصائح ذهبية

- **لا تستخدم `DB::raw` إلا إذا اضطررت** — Eloquent أأمن.
- **لا تضع منطق في Controller** — استخدم Services أو Actions.
- **لا تنسَ `try-catch` في العمليات الحساسة** (Payments, File Uploads).
- **لا تُرجع `password` في أي Resource** — حتى لو hashed.
- **استخدم `API Resource` دائماً** — لا تُرجع Model مباشرة.
- **اختبر Policy على كل Action** — حتى لو متأكد.

---

**💪 إذا قدرت تسوي المشروع كامل بناءً على هذه القائمة، فأنت جاهز لأي مشروع Laravel حقيقي!**
