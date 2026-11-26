# Laravel CRM AI

Package `nodeservice/laravel-crm-ai` cung cấp widget viết bài, cấu hình key AI riêng và HTTP client có chữ ký máy chủ cho NodeService CRM. Hỗ trợ PHP 8.2+ với Laravel 10–13. Laravel 13 dùng PHP 8.3+.

## Cài vào website mới

### Cài trực tiếp từ GitHub

Trong lúc package chưa được đăng ký trên Packagist, chạy tại thư mục chứa `artisan`:

```bash
composer config repositories.crm-ai vcs https://github.com/phamtuyennasani/laravel-crm-ai
composer require nodeservice/laravel-crm-ai:^1.0
php artisan crm-ai:install --configure
```

Sau khi package có trên Packagist, có thể bỏ lệnh cấu hình repository và cài trực tiếp bằng `composer require`.

### Cài bằng ZIP artifact

Đặt file `nodeservice-laravel-crm-ai-1.2.0.zip` vào thư mục `packages` của website, rồi chạy tại thư mục chứa `artisan`.

```bash
composer config repositories.crm-ai artifact ./packages
composer require nodeservice/laravel-crm-ai:^1.0
php artisan crm-ai:install --configure
```

Lệnh hỏi URL CRM, Website ID và token bằng ô nhập ẩn. Package tự đăng ký provider, tạo `config/crm-ai.php`, kho cấu hình mã hóa và khóa ký P-256. Lệnh cài có thể chạy lại. Bản phân phối ZIP dùng Composer artifact repository, phù hợp sao chép sang nhiều website hoặc đưa vào repository Composer nội bộ.

Lưu khóa công khai được in ra tại **CRM → Website → Kết nối API → Đăng ký khóa ký**. Có thể lấy lại bằng `php artisan crm-ai:public-key`. Khi đã đăng ký, CRM yêu cầu chữ ký cho từng yêu cầu. Giữ token và khóa riêng trong `storage/app/private`, sao lưu cùng dữ liệu cấu hình website.

## Phân quyền

Đặt quyền viết và quyền quản lý cấu hình theo hệ thống quyền của website trong `config/crm-ai.php`.

```php
'abilities' => [
    'write' => ['articles.create', 'articles.update'],
    'manage' => ['settings.update'],
],
```

Nếu website dùng Gate riêng, định nghĩa `crm-ai.write` và `crm-ai.manage` trong `AppServiceProvider` theo chính sách biên tập của ứng dụng. Giá trị mặc định chỉ cấp quyền khi các Gate này cho phép. Route mặc định dùng middleware `web`, `auth`, CSRF và giới hạn tần suất cấp chữ ký. Có thể thêm guard hoặc middleware riêng trong `routes.middleware`.

## Gắn vào form bài viết

Form hiện có cần ID và `@csrf`. Thêm component bên trong form hoặc cạnh nút lưu.

```blade
<x-crm-ai::writer
    form="#article-form"
    :fields="[
        'Title' => '[name=title]',
        'Content' => '[name=body]',
        'Slug' => '[name=slug]',
        'Desc' => '[name=summary]',
        'Description' => '[name=seo_description]',
        'Keywords' => '[name=keywords]',
    ]"
/>
```

Widget điền bài vào các trường đã map. Biên tập viên bấm lưu bằng chức năng hiện có của website. Script tải trực tiếp từ CRM, nên trình duyệt cần truy cập được URL CRM. CSP của website nếu có cần cho phép origin CRM trong `script-src` và `connect-src`, cùng nonce cho script khởi tạo theo chính sách ứng dụng.

Với CKEditor, TinyMCE hoặc form có quy tắc riêng, nạp `<x-crm-ai::script />` rồi gọi `AIWriter.mount()` bằng mapping JavaScript của website. Lấy cấu hình key riêng qua `app(\NodeService\CrmAi\CrmAi::class)->mountCredentials()`. `Content` có thể nhận `{ selector: '[name=body]', setValue: (element, value) => editor.setData(value) }`. BaseCodeAW giữ mapping CKEditor và các trường đa ngôn ngữ trong view adapter của ứng dụng.

## Cấu hình AI riêng

Thêm component sau ngoài các form khác trên trang cấu hình đã đăng nhập.

```blade
<x-crm-ai::settings />
```

Package mặc định mã hóa cấu hình riêng bằng Laravel `APP_KEY` vào `storage/app/private/crm-ai-credentials.enc`. Cài đặt mặc định hoạt động độc lập với database của ứng dụng. Để trống API key khi lưu sẽ giữ key hiện tại. Chọn xóa để gỡ cấu hình riêng. Khi chuyển máy, giữ `APP_KEY` cùng file cấu hình hoặc nhập lại key.

Với website đã có cột cấu hình mã hóa, có thể cấu hình `credentials.model`, `credentials.id` và `credentials.attribute`. Lệnh `crm-ai:install` chỉ thêm cột khi chưa tồn tại. `credentials.id` mặc định `1`, giá trị `null` dùng bản ghi đầu tiên để tương thích module BaseCodeAW cũ. Provider tự bổ sung cast mã hóa và ẩn thuộc tính này khi serialize model. Có thể bind interface `NodeService\CrmAi\Contracts\CredentialsStore` để dùng kho cấu hình của ứng dụng.

Theo luồng widget gọi trực tiếp CRM, key AI riêng được đưa vào JavaScript trên trang biên tập có xác thực. Site token và khóa ký máy chủ nằm ở backend. Các trang render component được đặt `no-store`, debug collector được tắt trước khi lấy thông tin nhạy cảm.

## Dùng API từ Laravel

```php
use NodeService\CrmAi\CrmAi;

$response = app(CrmAi::class)->http()
    ->withHeaders(['Idempotency-Key' => $requestId])
    ->post('/v1/article-jobs', [
        'mode' => 'preview',
        'model' => $model,
        'keyword' => $keyword,
        'tone' => 'Chuyên nghiệp',
        'style' => 'Hướng dẫn',
        'length' => 1000,
    ]);
```

HTTP client tự gửi Bearer token và ký đúng method, path/query, body, `Idempotency-Key`, `If-Match` cho mỗi lượt gửi. Giữ nguyên mã yêu cầu và nội dung khi thử lại sau lỗi mạng. CRM trả cùng job cho yêu cầu đã nhận, giữ một lượt. Với việc dời lịch, truyền header `If-Match` theo version hiện tại.

## Cấu hình server và cache

Có thể dùng `CRM_WIDGET_ENABLED`, `CRM_API_URL`, `CRM_SITE_ID`, `CRM_SITE_TOKEN` trên server để ghi đè file cấu hình kết nối. `crm-ai:install --configure` lưu vào file riêng, nên các biến môi trường đã đặt sẽ tiếp tục được ưu tiên. File kết nối mặc định `storage/app/private/crm-widget.json` và khóa ký mặc định `storage/app/private/crm-signing.pem` khớp module BaseCodeAW trước đây.

Sau khi sửa cấu hình hoặc nâng cấp package, làm mới config, route và view cache theo quy trình triển khai Laravel. Khi thay khóa ký, đăng ký lại khóa công khai trong CRM. Việc đăng ký hoặc đổi khóa yêu cầu phiên quản trị CRM và xác nhận mật khẩu.

## Phát triển package

```bash
composer install
composer test
composer archive --format=zip --dir=dist
```

Thư mục `vendor` và các file kiểm thử được loại khỏi ZIP. Đổi version trước khi phân phối bản nâng cấp để Composer kiểm tra đúng phiên bản và checksum.

## Phát hành và Packagist

Repo giữ nguyên giấy phép `proprietary`. Phiên bản Composer được lấy từ Git tag, nên `composer.json` không khai báo trường `version`.

Trước khi phát hành bản mới, chạy `composer validate --strict` và `composer test`, commit mã nguồn, rồi tạo và đẩy tag phiên bản, ví dụ:

```bash
git tag -a v1.2.1 -m "Release v1.2.1"
git push origin main
git push origin v1.2.1
```

Để đăng ký package sau này, gửi URL `https://github.com/phamtuyennasani/laravel-crm-ai` tại [Packagist Submit](https://packagist.org/packages/submit). Bản `v1.2.0` đã có sẵn trong repo. Sau khi đăng ký, cấu hình cập nhật tự động trên Packagist theo tài khoản của bạn. Quyền sử dụng mã nguồn tiếp tục theo giấy phép hiện tại.

GitHub source ZIP lấy phiên bản qua tag. Nếu cần ZIP artifact để cài offline, chạy `composer archive` tại tag phát hành và đổi trường `version` trong `composer.json` của bản artifact thành đúng số phiên bản trước khi đóng gói; giữ repo Git không có trường này.

## Đa ngôn ngữ

Từ phiên bản 1.1.0, cấu hình `languages: {source, targets}` trong AIConfig và mapping theo locale. Viết, duyệt bản gốc trước rồi tạo từng bản dịch từ nội dung đã chỉnh trên form. Mỗi bản dùng một job/lượt riêng; bản dịch không ghi đè bản gốc. [Hướng dẫn và ví dụ Laravel/PHP đầy đủ](docs/multilingual.md).

### Selector ngôn ngữ gọn

Từ 1.1.1, khai báo một lần `fields: { Title: '[name="name[$lang]"]', Content: '[name="content[$lang]"]' }`. Widget tự thay `$lang` theo ngôn ngữ đang xử lý. Selector cố định không chứa `$lang` chỉ dùng cho bản gốc trong mapping tự động, phù hợp slug/SEO dùng chung. `fieldsByLocale` vẫn có thể thay mapping của một locale có tên trường khác quy luật. Trong PHP dùng chuỗi nháy đơn để giữ `$lang` nguyên dạng. Xem [ví dụ đầy đủ](docs/multilingual.md).

## Liên kết bài gốc và bản dịch

Từ 1.2.0, truyền mã bài ổn định qua `articleRef` trong AIConfig, `article-ref` trong component Laravel hoặc `article_ref` trong options PHP. Mọi ngôn ngữ và lần viết lại của cùng bài dùng chung mã; CRM tách nhóm theo website đã xác thực. Truyền thêm `sourceJobId` / `source-job-id` / `source_job_id` khi đã lưu lần AI nguồn được chấp nhận.

CRM có **Yêu cầu viết → Nhóm theo bài gốc**, hiển thị bản gốc và các phiên bản ngôn ngữ cùng nhau dù yêu cầu từ nhiều website đến xen kẽ. Website cần lưu mã bài và lần nguồn cùng bản ghi khi người dùng bấm lưu; widget phát sự kiện `crm-ai:article-group` để hỗ trợ việc này. [Hướng dẫn tích hợp và lưu metadata](docs/article-groups.md).
