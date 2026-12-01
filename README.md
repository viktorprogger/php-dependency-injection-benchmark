# PHP Dependency Injection Benchmark

![PHP Version](https://img.shields.io/badge/PHP-8.4-blue?logo=php) ![Docker Version](https://img.shields.io/badge/Docker-%2A-lightgrey?logo=docker) ![OS](https://img.shields.io/badge/OS-ubuntu%20latest-blue?logo=ubuntu) ![Memory](https://img.shields.io/badge/Memory-500MB-blue) ![CPU](https://img.shields.io/badge/CPU-1%20Core-blue)

![PHP Dependency Injection Benchmark](images/php-dependency-injection-benchmark.jpg)

Dependency injection (DI) containers manage the creation and wiring of object dependencies, allowing applications to remain decoupled and easier to maintain.
Testing these containers verifies that they resolve dependencies correctly and perform efficiently, which is vital for application reliability.

This repository benchmarks different dependency injection containers.

**The "quickly" container is maintained by the same author as this benchmark, and the results may be unconsciously biased.**

To reduce favoritism, results are averaged over multiple runs and, where possible, multiple configurations of each container are benchmarked.

Detailed benchmark data, including environment details and dependency versions, is available in [`run_summary.yaml`](run_summary.yaml).
Raw outputs for each monthly run are archived under the [`archive`](archive) directory with date-based subdirectories.

## 📂 Test Files

The benchmark defines three dependency graphs used for testing.

- `src/classes-06.php` (`f06`): 6 classes.
- `src/classes-16.php` (`p16`): 16 classes.
- `src/classes-26.php` (`z26`): 26 classes.

The class names (`f06`, `p16`, `z26`) follow a group-unique letter plus total class count in the group to avoid overlap.

Each file contains all required classes and avoids autoloading so that container performance measurements exclude file-loading overhead.
Each test is executed with and without container startup time to measure resolution speed and initialization cost.

## 🚀 Running individual benchmarks

Build the container and execute a benchmark using docker:

```sh
docker build -t di-benchmark-php-di -f containers/php-di/Dockerfile .
docker run --rm -v "$PWD:/out" di-benchmark-php-di php benchmark.php f06 1
```

The build step prepares the image for the chosen container, and the run command executes a single run of the specified test (for example, `f06`). The resulting `results.json` file will be written to the current directory.

Some containers perform extra work during the image build; for example, `ray-di.compiled` precompiles its dependencies automatically.

## 🧩 Containers

| Name+Link | Run combinations | Description |
| --- | --- | --- |
| [Aura.Di](https://github.com/auraphp/Aura.Di) | configured transient | Configurable DI container with lazy loading and service factories |
| [Yii3 DI](https://github.com/yiisoft/di) | configured singleton, reflection singleton | PSR-11 compatible DI container with definitions and auto-wiring |
| [PHP-DI](https://github.com/PHP-DI/PHP-DI) | reflection singleton | Autowiring, annotations, and compiled container support |
| [Pimple](https://github.com/silexphp/Pimple) | configured singleton, configured transient | Lightweight closure-based container |
| [Symfony DI](https://github.com/symfony/dependency-injection) | compiled singleton | Feature-rich container with configuration and compilation |
| [Laravel Container](https://github.com/laravel/framework) | configured transient, reflection singleton, reflection transient | Framework-integrated container with automatic resolution and binding |
| [Nette DI](https://github.com/nette/di) | compiled singleton | High-performance compiled container |
| [Auryn](https://github.com/rdlowrey/auryn) | reflection transient | Auryn is a dependency injector for bootstrapping object-oriented PHP applications. |
| [Dice](https://github.com/Level-2/Dice) | configured singleton, reflection transient | A minimalist dependency injection container for PHP. |
| [Laminas ServiceManager](https://github.com/laminas/laminas-servicemanager) | reflection singleton | Factory-driven dependency injection container |
| [League Container](https://github.com/thephpleague/container) | configured transient, reflection transient | A fast and intuitive dependency injection container. |
| [Phalcon](https://github.com/phalcon/cphalcon) | configured singleton, configured transient | A PHP extension built for performance |
| [PHP (baseline)](https://www.php.net/) |  | Manual instantiation of dependencies with simple caching |
| [Quickly](https://github.com/Idrinth/quickly) | compiled singleton, configured singleton, reflection singleton | A fast dependency injection container featuring build time resolution. |
| [Ray.Di](https://github.com/ray-di/Ray.Di) | compiled transient, reflection transient | DI and AOP framework for PHP inspired by Google Guice |
| [Zen](https://github.com/woohoolabs/zen) | compiled singleton | Woohoo Labs. Zen DI Container and preload file generator |
## Latest Results

Run from 2026-12-01

### 📊 f06

Small dependency graph including 6 classes total (excluding container startup time)

![📊 f06](images/speed_comparison_without_startup_f06.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Aura-di(Configured, Transient) | ^5.0 | 1ms, 323µs, 485ns | 907µs, 897ns | 1ms, 813µs, 173ns |
| Auryn(Reflection, Transient) | ^1.4 | 325ms, 946µs, 807ns | 192ms, 4µs, 919ns | 411ms, 795µs, 854ns |
| Dice(Configured, Singleton) | ^4.0 | 645µs, 828ns | 420µs, 93ns | 890µs, 970ns |
| Dice(Reflection, Transient) | ^4.0 | 44ms, 35µs, 506ns | 35ms, 100µs, 936ns | 52ms, 587µs, 32ns |
| Laminas-servicemanager(Reflection, Singleton) | ^4.4 | 855µs, 588ns | 733µs, 137ns | 1ms, 148µs, 939ns |
| Laravel(Configured, Transient) | ^12.28 | 341ms, 129µs, 946ns | 247ms, 212µs, 886ns | 404ms, 785µs, 871ns |
| Laravel(Reflection, Singleton) | ^12.28 | 2ms, 846µs, 312ns | 1ms, 830µs, 101ns | 3ms, 836µs, 870ns |
| Laravel(Reflection, Transient) | ^12.28 | 528ms, 70µs, 640ns | 462ms, 425µs, 947ns | 593ms, 859µs, 910ns |
| League(Configured, Transient) | ^5.1 | 871ms, 541µs, 619ns | 576ms, 124µs, 906ns | 1s, 192ms, 214µs, 12ns |
| League(Reflection, Transient) | ^5.1 | 569ms, 886µs, 589ns | 379ms, 185µs, 914ns | 731ms, 760µs, 25ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 1ms, 650µs, 23ns | 1ms, 596µs, 927ns | 1ms, 941µs, 919ns |
| Phalcon(Configured, Singleton) | ^5 | 1ms, 631µs, 927ns | 1ms, 461µs, 982ns | 1ms, 796µs, 7ns |
| Phalcon(Configured, Transient) | ^5 | 155ms, 174µs, 899ns | 107ms, 481µs, 2ns | 211ms, 489µs, 915ns |
| Php-baseline |  | 555µs, 38ns | 482µs, 82ns | 627µs, 40ns |
| Php-di(Reflection, Singleton) | ^7.0 | 670µs, 456ns | 622µs, 987ns | 974µs, 178ns |
| Pimple(Configured, Singleton) | ^3.5 | 651µs, 621ns | 622µs, 987ns | 705µs, 957ns |
| Pimple(Configured, Transient) | ^3.5 | 78ms, 371µs, 882ns | 54ms, 432µs, 153ns | 103ms, 910µs, 923ns |
| Quickly(Compiled, Singleton) | dev-master | 410µs, 842ns | 397µs, 920ns | 452µs, 995ns |
| Quickly(Configured, Singleton) | dev-master | 1ms, 308µs, 798ns | 1ms, 285µs, 791ns | 1ms, 332µs, 44ns |
| Quickly(Reflection, Singleton) | dev-master | 1ms, 335µs, 763ns | 1ms, 303µs, 911ns | 1ms, 458µs, 883ns |
| Ray-di(Compiled, Transient) | ^2.16 | 2s, 271ms, 788µs, 835ns | 1s, 137ms, 231µs, 111ns | 3s, 156ms, 357µs, 49ns |
| Ray-di(Reflection, Transient) | ^2.16 | 207ms, 480µs, 1ns | 144ms, 762µs, 39ns | 290ms, 912µs, 151ns |
| Symfony(Compiled, Singleton) | ^7.0 | 601µs, 315ns | 586µs, 32ns | 612µs, 974ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 670µs, 99ns | 592µs, 947ns | 885µs, 963ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 956µs, 130ns | 739µs, 812ns | 1ms, 361µs, 131ns |
| Zen(Compiled, Singleton) | ^3.1 | 858µs, 283ns | 725µs, 984ns | 1ms, 511µs, 812ns |

</details>

### 🚀 f06 startup

Small dependency graph including 6 classes total (includes container startup time)

![🚀 f06 startup](images/speed_comparison_with_startup_f06.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Aura-di(Configured, Transient) | ^5.0 | 1ms, 636µs, 433ns | 1ms, 346µs, 826ns | 2ms, 634µs, 48ns |
| Auryn(Reflection, Transient) | ^1.4 | 313ms, 498µs, 735ns | 196ms, 866µs, 35ns | 431ms, 44µs, 101ns |
| Dice(Configured, Singleton) | ^4.0 | 2ms, 23µs, 53ns | 1ms, 914µs, 24ns | 2ms, 364µs, 873ns |
| Dice(Reflection, Transient) | ^4.0 | 38ms, 631µs, 272ns | 36ms, 309µs, 957ns | 41ms, 527µs, 986ns |
| Laminas-servicemanager(Reflection, Singleton) | ^4.4 | 528µs, 73ns | 416µs, 40ns | 1ms, 363µs, 39ns |
| Laravel(Configured, Transient) | ^12.28 | 321ms, 851µs, 873ns | 192ms, 820µs, 72ns | 400ms, 908µs, 946ns |
| Laravel(Reflection, Singleton) | ^12.28 | 2ms, 135µs, 372ns | 1ms, 692µs, 56ns | 3ms, 265µs, 857ns |
| Laravel(Reflection, Transient) | ^12.28 | 405ms, 561µs, 852ns | 351ms, 2µs, 931ns | 460ms, 814µs, 952ns |
| League(Configured, Transient) | ^5.1 | 985ms, 1µs, 206ns | 758ms, 3µs, 950ns | 1s, 206ms, 676µs, 959ns |
| League(Reflection, Transient) | ^5.1 | 532ms, 112µs, 336ns | 378ms, 218µs, 889ns | 722ms, 620µs, 10ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 1ms, 601µs, 386ns | 1ms, 546µs, 859ns | 1ms, 889µs, 944ns |
| Phalcon(Configured, Singleton) | ^5 | 2ms, 417µs, 922ns | 1ms, 899µs, 3ns | 2ms, 912µs, 44ns |
| Phalcon(Configured, Transient) | ^5 | 154ms, 549µs, 551ns | 114ms, 947µs, 80ns | 207ms, 407µs, 951ns |
| Php-baseline |  | 528µs, 383ns | 452µs, 41ns | 622µs, 987ns |
| Php-di(Reflection, Singleton) | ^7.0 | 649µs, 952ns | 452µs, 995ns | 1ms, 884µs, 937ns |
| Pimple(Configured, Singleton) | ^3.5 | 779µs, 366ns | 753µs, 879ns | 900µs, 983ns |
| Pimple(Configured, Transient) | ^3.5 | 84ms, 156µs, 751ns | 63ms, 237µs, 190ns | 106ms, 22µs, 834ns |
| Quickly(Compiled, Singleton) | dev-master | 863µs, 385ns | 787µs, 973ns | 1ms, 22µs, 100ns |
| Quickly(Configured, Singleton) | dev-master | 1ms, 236µs, 581ns | 1ms, 111µs, 30ns | 1ms, 976µs, 13ns |
| Quickly(Reflection, Singleton) | dev-master | 808µs, 882ns | 710µs, 10ns | 1ms, 322µs, 31ns |
| Ray-di(Compiled, Transient) | ^2.16 | 2s, 120ms, 262µs, 2ns | 1s, 124ms, 100µs, 923ns | 3s, 516ms, 401µs, 52ns |
| Ray-di(Reflection, Transient) | ^2.16 | 216ms, 799µs, 283ns | 151ms, 209µs, 831ns | 294ms, 118µs, 881ns |
| Symfony(Compiled, Singleton) | ^7.0 | 398µs, 87ns | 360µs, 12ns | 422µs |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 662µs, 851ns | 429µs, 868ns | 1ms, 945µs, 972ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 1ms, 54µs, 191ns | 796µs, 79ns | 3ms, 85µs, 851ns |
| Zen(Compiled, Singleton) | ^3.1 | 796µs, 294ns | 599µs, 145ns | 2ms, 383µs, 947ns |

</details>

### 📊 fin06

Small interface-based dependency graph including 6 interfaces total (excluding container startup time)

![📊 fin06](images/speed_comparison_interfaces_without_startup06.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Aura-di(Configured, Transient) | ^5.0 | 1ms, 48µs, 398ns | 780µs, 820ns | 1ms, 393µs, 79ns |
| Dice(Configured, Singleton) | ^4.0 | 576µs, 686ns | 440µs, 835ns | 705µs, 957ns |
| Laravel(Configured, Transient) | ^12.28 | 305ms, 386µs, 614ns | 228ms, 121µs, 42ns | 377ms, 378µs, 940ns |
| League(Configured, Transient) | ^5.1 | 7s, 392ms, 682µs, 361ns | 4s, 828ms, 823µs, 804ns | 9s, 575ms, 383µs, 901ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 2ms, 817µs, 893ns | 2ms, 739µs, 906ns | 3ms, 175µs, 973ns |
| Phalcon(Configured, Singleton) | ^5 | 1ms, 534µs, 128ns | 1ms, 222µs, 133ns | 1ms, 892µs, 89ns |
| Phalcon(Configured, Transient) | ^5 | 155ms, 768µs, 966ns | 115ms, 726µs, 947ns | 213ms, 237µs, 47ns |
| Pimple(Configured, Singleton) | ^3.5 | 986µs, 123ns | 969µs, 886ns | 1ms, 3µs, 26ns |
| Pimple(Configured, Transient) | ^3.5 | 101ms, 849µs, 961ns | 100ms, 504µs, 159ns | 103ms, 150µs, 129ns |
| Quickly(Compiled, Singleton) | dev-master | 852µs, 513ns | 783µs, 205ns | 1ms, 92µs, 910ns |
| Quickly(Configured, Singleton) | dev-master | 3ms, 373µs, 193ns | 3ms, 92µs, 50ns | 4ms, 724µs, 979ns |
| Ray-di(Compiled, Transient) | ^2.16 | 2s, 562ms, 107µs, 324ns | 1s, 139ms, 840µs, 126ns | 3s, 229ms, 197µs, 25ns |
| Symfony(Compiled, Singleton) | ^7.0 | 842µs, 428ns | 753µs, 879ns | 1ms, 133µs, 918ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 438µs, 261ns | 398µs, 159ns | 626µs, 87ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 415µs, 86ns | 354µs, 51ns | 795µs, 125ns |
| Zen(Compiled, Singleton) | ^3.1 | 930µs, 809ns | 756µs, 978ns | 1ms, 586µs, 914ns |

</details>

### 🚀 fin06 startup

Small interface-based dependency graph including 6 interfaces total (includes container startup time)

![🚀 fin06 startup](images/speed_comparison_interfaces_with_startup06.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Aura-di(Configured, Transient) | ^5.0 | 1ms, 54µs, 596ns | 808µs, 954ns | 1ms, 961µs, 946ns |
| Dice(Configured, Singleton) | ^4.0 | 1ms, 586µs, 151ns | 936µs, 985ns | 2ms, 501µs, 10ns |
| Laravel(Configured, Transient) | ^12.28 | 258ms, 890µs, 795ns | 172ms, 720µs, 909ns | 363ms, 582µs, 134ns |
| League(Configured, Transient) | ^5.1 | 7s, 392ms, 59µs, 493ns | 4s, 596ms, 343µs, 994ns | 9s, 757ms, 348µs, 60ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 2ms, 891µs, 325ns | 2ms, 803µs, 802ns | 3ms, 277µs, 63ns |
| Phalcon(Configured, Singleton) | ^5 | 1ms, 575µs, 16ns | 1ms, 205µs, 205ns | 2ms, 5µs, 100ns |
| Phalcon(Configured, Transient) | ^5 | 166ms, 165µs, 232ns | 114ms, 283µs, 84ns | 210ms, 675µs, 954ns |
| Pimple(Configured, Singleton) | ^3.5 | 885µs, 987ns | 777µs, 6ns | 1ms, 283µs, 168ns |
| Pimple(Configured, Transient) | ^3.5 | 76ms, 507µs, 997ns | 74ms, 869µs, 871ns | 79ms, 231µs, 977ns |
| Quickly(Compiled, Singleton) | dev-master | 375µs, 914ns | 360µs, 12ns | 399µs, 827ns |
| Quickly(Configured, Singleton) | dev-master | 4ms, 865µs, 765ns | 4ms, 531µs, 860ns | 6ms, 173µs, 849ns |
| Ray-di(Compiled, Transient) | ^2.16 | 2s, 371ms, 220µs, 993ns | 1s, 151ms, 127µs, 815ns | 3s, 250ms, 22µs, 888ns |
| Symfony(Compiled, Singleton) | ^7.0 | 599µs, 694ns | 576µs, 972ns | 625µs, 848ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 572µs, 299ns | 408µs, 887ns | 1ms, 753µs, 91ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 1ms, 165µs, 843ns | 808µs | 3ms, 437µs, 995ns |
| Zen(Compiled, Singleton) | ^3.1 | 814µs, 509ns | 606µs, 60ns | 2ms, 402µs, 67ns |

</details>

### 📊 p16

Medium size dependency graph including 16 classes total. Skipped for the slowest DI-Containers for runtime reasons. (excluding container startup time)

![📊 p16](images/speed_comparison_without_startup_p16.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Aura-di(Configured, Transient) | ^5.0 | 4ms, 196µs, 95ns | 2ms, 825µs, 21ns | 5ms, 548µs |
| Dice(Configured, Singleton) | ^4.0 | 727µs, 796ns | 454µs, 902ns | 921µs, 10ns |
| Dice(Reflection, Transient) | ^4.0 | 7s, 621ms, 763µs, 658ns | 5s, 240ms, 118µs, 980ns | 10s, 118ms, 896µs, 7ns |
| Laminas-servicemanager(Reflection, Singleton) | ^4.4 | 413µs, 441ns | 394µs, 821ns | 499µs, 963ns |
| Laravel(Reflection, Singleton) | ^12.28 | 2ms, 835µs, 83ns | 2ms, 27µs, 34ns | 4ms, 174µs, 947ns |
| Laravel(Reflection, Transient) | ^12.28 | 64s, 278ms, 829µs, 169ns | 49s, 922ms, 506µs, 809ns | 83s, 61ms, 686µs, 992ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 3ms, 435µs, 897ns | 3ms, 330µs, 945ns | 3ms, 957µs, 986ns |
| Phalcon(Configured, Singleton) | ^5 | 2ms, 162µs, 814ns | 1ms, 296µs, 997ns | 3ms, 512µs, 859ns |
| Php-baseline |  | 469µs, 613ns | 290µs, 155ns | 780µs, 820ns |
| Php-di(Reflection, Singleton) | ^7.0 | 868µs, 940ns | 788µs, 927ns | 1ms, 280µs, 69ns |
| Pimple(Configured, Singleton) | ^3.5 | 1ms, 88µs, 881ns | 1ms, 881ns | 1ms, 422µs, 882ns |
| Pimple(Configured, Transient) | ^3.5 | 10s, 955ms, 854µs, 225ns | 7s, 836ms, 28µs, 99ns | 14s, 571ms, 804µs, 46ns |
| Quickly(Compiled, Singleton) | dev-master | 417µs, 17ns | 395µs, 59ns | 450µs, 849ns |
| Quickly(Configured, Singleton) | dev-master | 1ms, 110µs, 100ns | 1ms, 29µs, 968ns | 1ms, 416µs, 921ns |
| Quickly(Reflection, Singleton) | dev-master | 1ms, 55µs, 312ns | 1ms, 24µs, 961ns | 1ms, 215µs, 219ns |
| Symfony(Compiled, Singleton) | ^7.0 | 759µs, 792ns | 742µs, 912ns | 807µs, 46ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 627µs, 708ns | 545µs, 24ns | 887µs, 155ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 652µs, 861ns | 581µs, 979ns | 1ms, 178µs, 979ns |
| Zen(Compiled, Singleton) | ^3.1 | 438µs, 451ns | 377µs, 893ns | 891µs, 923ns |

</details>

### 🚀 p16 startup

Medium size dependency graph including 16 classes total. Skipped for the slowest DI-Containers for runtime reasons. (includes container startup time)

![🚀 p16 startup](images/speed_comparison_with_startup_p16.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Aura-di(Configured, Transient) | ^5.0 | 5ms, 687µs, 570ns | 4ms, 18µs, 68ns | 7ms, 60µs, 50ns |
| Dice(Configured, Singleton) | ^4.0 | 1ms, 858µs, 901ns | 1ms, 291µs, 990ns | 2ms, 573µs, 966ns |
| Dice(Reflection, Transient) | ^4.0 | 6s, 587ms, 75µs, 948ns | 5s, 98ms, 632µs, 97ns | 10s, 203ms, 949µs, 928ns |
| Laminas-servicemanager(Reflection, Singleton) | ^4.4 | 792µs, 837ns | 653µs, 28ns | 1ms, 729µs, 11ns |
| Laravel(Reflection, Singleton) | ^12.28 | 4ms, 418µs, 706ns | 3ms, 123µs, 44ns | 5ms, 386µs, 114ns |
| Laravel(Reflection, Transient) | ^12.28 | 69s, 623ms, 418µs, 116ns | 63s, 406ms, 144µs, 857ns | 83s, 264ms, 57µs, 874ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 3ms, 671µs, 979ns | 3ms, 418µs, 922ns | 4ms, 996µs, 61ns |
| Phalcon(Configured, Singleton) | ^5 | 2ms, 439µs, 498ns | 1ms, 428µs, 842ns | 2ms, 997µs, 875ns |
| Php-baseline |  | 442µs, 862ns | 298µs, 23ns | 778µs, 913ns |
| Php-di(Reflection, Singleton) | ^7.0 | 1ms, 244µs, 521ns | 893µs, 831ns | 3ms, 443µs, 2ns |
| Pimple(Configured, Singleton) | ^3.5 | 1ms, 100µs, 158ns | 1ms, 60µs, 9ns | 1ms, 307µs, 10ns |
| Pimple(Configured, Transient) | ^3.5 | 10s, 964ms, 193µs, 892ns | 7s, 213ms, 227µs, 987ns | 14s, 231ms, 952µs, 905ns |
| Quickly(Compiled, Singleton) | dev-master | 923µs, 395ns | 813µs, 7ns | 1ms, 127µs, 4ns |
| Quickly(Configured, Singleton) | dev-master | 1ms, 234µs, 674ns | 1ms, 135µs, 826ns | 1ms, 840µs, 114ns |
| Quickly(Reflection, Singleton) | dev-master | 808µs, 763ns | 733µs, 137ns | 1ms, 348µs, 18ns |
| Symfony(Compiled, Singleton) | ^7.0 | 590µs, 324ns | 562µs, 906ns | 617µs, 980ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 983µs, 190ns | 725µs, 984ns | 2ms, 527µs, 952ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 1ms, 114µs, 797ns | 821µs, 828ns | 3ms, 91µs, 96ns |
| Zen(Compiled, Singleton) | ^3.1 | 1ms, 110µs, 911ns | 855µs, 922ns | 3ms, 130µs, 912ns |

</details>

### 📊 pin16

Medium size interface-based dependency graph including 16 interfaces total. Skipped for the slowest DI-Containers for runtime reasons. (excluding container startup time)

![📊 pin16](images/speed_comparison_interfaces_without_startup16.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Aura-di(Configured, Transient) | ^5.0 | 1ms, 457µs, 95ns | 931µs, 978ns | 1ms, 956µs, 939ns |
| Dice(Configured, Singleton) | ^4.0 | 847µs, 578ns | 463µs, 8ns | 1ms, 23µs, 769ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 1ms, 954µs, 698ns | 1ms, 879µs, 930ns | 2ms, 269µs, 29ns |
| Phalcon(Configured, Singleton) | ^5 | 2ms, 435µs, 255ns | 1ms, 216µs, 888ns | 3ms, 409µs, 862ns |
| Pimple(Configured, Singleton) | ^3.5 | 1ms, 3µs, 575ns | 984µs, 907ns | 1ms, 13µs, 994ns |
| Pimple(Configured, Transient) | ^3.5 | 11s, 643ms, 367µs, 576ns | 8s, 744ms, 24µs, 38ns | 14s, 325ms, 106µs, 859ns |
| Quickly(Compiled, Singleton) | dev-master | 395µs, 703ns | 378µs, 131ns | 452µs, 41ns |
| Quickly(Configured, Singleton) | dev-master | 3ms, 863µs, 334ns | 3ms, 811µs, 836ns | 3ms, 909µs, 111ns |
| Symfony(Compiled, Singleton) | ^7.0 | 836µs, 157ns | 812µs, 53ns | 887µs, 155ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 815µs, 606ns | 752µs, 925ns | 1ms, 174µs, 926ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 675µs, 559ns | 589µs, 847ns | 1ms, 260µs, 995ns |
| Zen(Compiled, Singleton) | ^3.1 | 842µs, 666ns | 715µs, 17ns | 1ms, 620µs, 54ns |

</details>

### 🚀 pin16 startup

Medium size interface-based dependency graph including 16 interfaces total. Skipped for the slowest DI-Containers for runtime reasons. (includes container startup time)

![🚀 pin16 startup](images/speed_comparison_interfaces_with_startup16.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Aura-di(Configured, Transient) | ^5.0 | 2ms, 674µs, 174ns | 1ms, 926µs, 898ns | 3ms, 536µs, 939ns |
| Dice(Configured, Singleton) | ^4.0 | 1ms, 951µs, 98ns | 1ms, 442µs, 909ns | 2ms, 505µs, 64ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 2ms, 362µs, 418ns | 2ms, 295µs, 17ns | 2ms, 779µs, 960ns |
| Phalcon(Configured, Singleton) | ^5 | 2ms, 201µs, 247ns | 1ms, 655µs, 101ns | 2ms, 938µs, 985ns |
| Pimple(Configured, Singleton) | ^3.5 | 1ms, 74µs, 4ns | 1ms, 31µs, 875ns | 1ms, 302µs, 3ns |
| Pimple(Configured, Transient) | ^3.5 | 11s, 826ms, 220µs, 11ns | 7s, 679ms, 602µs, 861ns | 14s, 859ms, 983µs, 205ns |
| Quickly(Compiled, Singleton) | dev-master | 421µs, 190ns | 405µs, 73ns | 465µs, 869ns |
| Quickly(Configured, Singleton) | dev-master | 2ms, 431µs, 58ns | 2ms, 310µs, 991ns | 3ms, 96µs, 818ns |
| Symfony(Compiled, Singleton) | ^7.0 | 413µs, 393ns | 398µs, 159ns | 438µs, 928ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 1ms, 301µs, 336ns | 926µs, 17ns | 3ms, 417µs, 968ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 1ms, 121µs, 401ns | 864µs, 982ns | 3ms, 261µs, 89ns |
| Zen(Compiled, Singleton) | ^3.1 | 1ms, 221µs, 799ns | 890µs, 970ns | 3ms, 694µs, 57ns |

</details>

### 📊 z26

Large dependency graph including a total of 26 classes. Skipped for all but the fastest DI-Containers for runtime reasons. (excluding container startup time)

![📊 z26](images/speed_comparison_without_startup_z26.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Laminas-servicemanager(Reflection, Singleton) | ^4.4 | 429µs, 320ns | 391µs, 6ns | 657µs, 81ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 2ms, 89µs, 810ns | 2ms, 1µs, 47ns | 2ms, 381µs, 86ns |
| Php-di(Reflection, Singleton) | ^7.0 | 456µs, 70ns | 411µs, 33ns | 744µs, 819ns |
| Pimple(Configured, Singleton) | ^3.5 | 627µs, 541ns | 603µs, 914ns | 649µs, 929ns |
| Quickly(Compiled, Singleton) | dev-master | 421µs, 667ns | 394µs, 821ns | 495µs, 910ns |
| Quickly(Configured, Singleton) | dev-master | 1ms, 322µs, 603ns | 1ms, 291µs, 990ns | 1ms, 436µs, 948ns |
| Quickly(Reflection, Singleton) | dev-master | 739µs, 240ns | 694µs, 990ns | 920µs, 57ns |
| Symfony(Compiled, Singleton) | ^7.0 | 930µs, 976ns | 792µs, 980ns | 1ms, 204µs, 13ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 866µs, 55ns | 749µs, 111ns | 1ms, 284µs, 837ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 639µs, 462ns | 548µs, 839ns | 1ms, 270µs, 55ns |
| Zen(Compiled, Singleton) | ^3.1 | 529µs, 694ns | 393µs, 867ns | 958µs, 204ns |

</details>

### 🚀 z26 startup

Large dependency graph including a total of 26 classes. Skipped for all but the fastest DI-Containers for runtime reasons. (includes container startup time)

![🚀 z26 startup](images/speed_comparison_with_startup_z26.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Laminas-servicemanager(Reflection, Singleton) | ^4.4 | 587µs, 320ns | 502µs, 109ns | 1ms, 281µs, 976ns |
| Nette-di(Compiled, Singleton) | ^3.2 | 1ms, 647µs, 186ns | 1ms, 595µs, 20ns | 1ms, 960µs, 992ns |
| Php-di(Reflection, Singleton) | ^7.0 | 1ms, 366µs, 925ns | 994µs, 920ns | 3ms, 679µs, 37ns |
| Pimple(Configured, Singleton) | ^3.5 | 1ms, 542µs, 663ns | 1ms, 345µs, 872ns | 2ms, 75µs, 910ns |
| Quickly(Compiled, Singleton) | dev-master | 420µs, 594ns | 399µs, 827ns | 482µs, 82ns |
| Quickly(Configured, Singleton) | dev-master | 1ms, 755µs, 666ns | 1ms, 612µs, 901ns | 2ms, 526µs, 998ns |
| Quickly(Reflection, Singleton) | dev-master | 1ms, 311µs, 612ns | 1ms, 160µs, 860ns | 2ms, 84µs, 970ns |
| Symfony(Compiled, Singleton) | ^7.0 | 598µs, 955ns | 576µs, 972ns | 655µs, 889ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 669µs, 360ns | 474µs, 929ns | 2ms, 162µs, 933ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 572µs, 752ns | 423µs, 908ns | 1ms, 801µs, 13ns |
| Zen(Compiled, Singleton) | ^3.1 | 615µs, 906ns | 447µs, 34ns | 1ms, 862µs, 49ns |

</details>

### 📊 zin26

Large interface-based dependency graph including a total of 26 interfaces. Skipped for all but the fastest DI-Containers for runtime reasons. (excluding container startup time)

![📊 zin26](images/speed_comparison_interfaces_without_startup26.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Nette-di(Compiled, Singleton) | ^3.2 | 4ms, 9µs, 437ns | 3ms, 919µs, 124ns | 4ms, 538µs, 59ns |
| Pimple(Configured, Singleton) | ^3.5 | 735µs, 902ns | 708µs, 103ns | 763µs, 893ns |
| Quickly(Compiled, Singleton) | dev-master | 392µs, 365ns | 375µs, 32ns | 463µs, 8ns |
| Quickly(Configured, Singleton) | dev-master | 2ms, 334µs, 594ns | 2ms, 311µs, 944ns | 2ms, 438µs, 68ns |
| Symfony(Compiled, Singleton) | ^7.0 | 826µs, 334ns | 757µs, 217ns | 1ms, 29µs, 14ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 652µs, 837ns | 594µs, 139ns | 1ms, 111µs, 984ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 684µs, 762ns | 590µs, 801ns | 1ms, 351µs, 118ns |
| Zen(Compiled, Singleton) | ^3.1 | 713µs, 682ns | 568µs, 866ns | 1ms, 266µs, 2ns |

</details>

### 🚀 zin26 startup

Large interface-based dependency graph including a total of 26 interfaces. Skipped for all but the fastest DI-Containers for runtime reasons. (includes container startup time)

![🚀 zin26 startup](images/speed_comparison_interfaces_with_startup26.jpg)

<details>
<summary>View results</summary>

| Container | Version | Average | Minimum | Maximum |
| --- | --- | --- | --- | --- |
| Nette-di(Compiled, Singleton) | ^3.2 | 2ms, 881µs, 979ns | 2ms, 808µs, 94ns | 3ms, 283µs, 23ns |
| Pimple(Configured, Singleton) | ^3.5 | 1ms, 387µs, 95ns | 1ms, 332µs, 998ns | 1ms, 610µs, 994ns |
| Quickly(Compiled, Singleton) | dev-master | 394µs, 558ns | 374µs, 78ns | 465µs, 869ns |
| Quickly(Configured, Singleton) | dev-master | 2ms, 747µs, 488ns | 2ms, 467µs, 870ns | 3ms, 791µs, 93ns |
| Symfony(Compiled, Singleton) | ^7.0 | 446µs, 9ns | 410µs, 79ns | 497µs, 102ns |
| Yiisoft-di(Configured, Singleton) | ^1.4 | 962µs, 615ns | 752µs, 210ns | 2ms, 617µs, 120ns |
| Yiisoft-di(Reflection, Singleton) | ^1.4 | 1ms, 261µs, 210ns | 917µs, 196ns | 3ms, 426µs, 74ns |
| Zen(Compiled, Singleton) | ^3.1 | 621µs, 891ns | 479µs, 936ns | 1ms, 743µs, 78ns |

</details>

Questions, issues, and new containers are welcome!
