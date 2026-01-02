<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## About Laravel

Laravel is a web application framework with expressive, elegant syntax. We believe development must be an enjoyable and creative experience to be truly fulfilling. Laravel takes the pain out of development by easing common tasks used in many web projects, such as:

- [Simple, fast routing engine](https://laravel.com/docs/routing).
- [Powerful dependency injection container](https://laravel.com/docs/container).
- Multiple back-ends for [session](https://laravel.com/docs/session) and [cache](https://laravel.com/docs/cache) storage.
- Expressive, intuitive [database ORM](https://laravel.com/docs/eloquent).
- Database agnostic [schema migrations](https://laravel.com/docs/migrations).
- [Robust background job processing](https://laravel.com/docs/queues).
- [Real-time event broadcasting](https://laravel.com/docs/broadcasting).

Laravel is accessible, powerful, and provides tools required for large, robust applications.

## Learning Laravel

Laravel has the most extensive and thorough [documentation](https://laravel.com/docs) and video tutorial library of all modern web application frameworks, making it a breeze to get started with the framework.

You may also try the [Laravel Bootcamp](https://bootcamp.laravel.com), where you will be guided through building a modern Laravel application from scratch.

If you don't feel like reading, [Laracasts](https://laracasts.com) can help. Laracasts contains thousands of video tutorials on a range of topics including Laravel, modern PHP, unit testing, and JavaScript. Boost your skills by digging into our comprehensive video library.

## Laravel Sponsors

We would like to extend our thanks to the following sponsors for funding Laravel development. If you are interested in becoming a sponsor, please visit the [Laravel Partners program](https://partners.laravel.com).

### Premium Partners

- **[Vehikl](https://vehikl.com/)**
- **[Tighten Co.](https://tighten.co)**
- **[WebReinvent](https://webreinvent.com/)**
- **[Kirschbaum Development Group](https://kirschbaumdevelopment.com)**
- **[64 Robots](https://64robots.com)**
- **[Curotec](https://www.curotec.com/services/technologies/laravel/)**
- **[Cyber-Duck](https://cyber-duck.co.uk)**
- **[DevSquad](https://devsquad.com/hire-laravel-developers)**
- **[Jump24](https://jump24.co.uk)**
- **[Redberry](https://redberry.international/laravel/)**
- **[Active Logic](https://activelogic.com)**
- **[byte5](https://byte5.de)**
- **[OP.GG](https://op.gg)**

## Contributing

Thank you for considering contributing to the Laravel framework! The contribution guide can be found in the [Laravel documentation](https://laravel.com/docs/contributions).

## Code of Conduct

In order to ensure that the Laravel community is welcoming to all, please review and abide by the [Code of Conduct](https://laravel.com/docs/contributions#code-of-conduct).

## Security Vulnerabilities

If you discover a security vulnerability within Laravel, please send an e-mail to Taylor Otwell via [taylor@laravel.com](mailto:taylor@laravel.com). All security vulnerabilities will be promptly addressed.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).


# 定義了哪些命名空間(name space)，命名空間的基底目錄各為何？
|命名空間               | 基底目錄           |
|App\                  | app/               |
|Database\Factories\   | database/factories |
|Database\Seeders\     | database/seeders/  |
|Tests\                | tests/             |

# 必需(require)的套件&版本，以及專案開發過程必需(require-dev)的套件&版本

## 必需套件 (require):
|套件                  |版本
|php                   |^8.2
|laravel/framework     |^12.0
|laravel/tinker        |^2.10.1

## 開發套件 (require-dev):
|套件                 |版本
|fakerphp/faker       | ^1.23       
|laravel/pail         | ^1.2.2       
|laravel/pint         | ^1.24        
|laravel/sail         | ^1.41       
|mockery/mockery      | ^1.6         
|nunomaduro/collision | ^8.6        
|phpunit/phpunit      | ^11.5.3      

# laravel/framework 和 guzzlehttp/guzzle 套件在專案中的位置
|套件名稱               | 專案中的位置                         
| laravel/framework    | vendor/laravel/framework/           
| guzzlehttp/guzzle    | vendor/guzzlehttp/guzzle/           

# 在composer.lock檔案當中packages 區域的位置&套件資訊。

## 1.laravel/framework 
版本：v12.39.0
來源 URL：https://github.com/laravel/framework.git
相依套件 （部分）
doctrine/inflector
nesbot/carbon
symfony/console
symfony/http-foundation

## 2.guzzlehttp/guzzle
版本：v7.10.0  
來源 URL：https://github.com/guzzle/guzzle.git 
相依套件 （部分）
guzzlehttp/promises
guzzlehttp/psr7
psr/http-client

# laravel/framework及 guzzlehttp/guzzle兩個套件定義了哪些命名空間(name space)，命名空間的基底目錄各為何？

## laravel/framework
命名空間：Illuminate
基底目錄：vendor/guzzlehttp/guzzle/src/

## guzzlehttp/guzzle
命名空間：GuzzleHttp
基底目錄：vendor/guzzlehttp/guzzle/src/

# 請開啟專案當中的Controller類別，位於/app/HTTP/Controllers/Controller.php，請說出此類別在怎樣的namespace
命名空間：App\Providers

# 上述Controller 類別使用(use)了哪些其他類別，找出這些類別在那個套件、以及它們的程式碼

|使用的類別                                            |來源套件           |實際位置
|Illuminate\Foundation\Auth\Access\AuthorizesRequests |laravel/framework |vendor/laravel/framework/src/Illuminate/Foundation/Auth/Access/
|Illuminate\Foundation\Validation\ValidatesRequests   |laravel/framework |vendor/laravel/framework/src/Illuminate/Foundation/Validation/
|Illuminate\Routing\Controller                        |laravel/framework |vendor/laravel/framework/src/Illuminate/Routing/Controller.php
