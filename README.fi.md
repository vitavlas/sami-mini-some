# MiniSome

MiniSome on pieni some- tyylinen verkkosovellus, joka on toteutettu oppimisprojektina.

Projektin tavoitteena on opetella PHP ja MySQL välisen yhteyden perusteita. PHP- frameworkia ei käytetä. Projektin rakenne pidetään yksinkertaisena, jotta taustalla olevat perusasiat olisi helpompi ymmärtää.

## ✨ Ominaisuudet

* Julkaisujen katselu
* Uusien julkaisujen luominen
* Olemassa olevien julkaisujen muokkaaminen
* Julkaisujen poistaminen
* Yksinkertainen URL-osoitteisiin perustuva reititys
* Lomakkeiden validointi
* Virhe- ja onnistumisviestit
* Virheellisen käyttäjän syötteen käsittely
* SQL-injektioiden perussuojaus

## 🧱 Projektin Rakenne

Projektissa käytetään `index.php` tiedostoa yksinkertaisena front kontrollerina.

```
MINISOME/
├── config/
│   ├── database.php
│   ├── helpers.php
│   └── routes.php
├── includes/
│   ├── card.php
│   ├── footer.php
│   └── header.php
├── views/
│   ├── add_post.php
│   ├── delete_post.php
│   ├── edit_post.php
│   ├── home.php
│   ├── login.php
│   ├── logout.php
│   ├── profile.php
│   └── register.php
│
├── .htaccess
├── index.php
├── main.css
├── README.fi.md
└── README.md
```

## ⚙️ Asetukset

### Tietokanta

```sql
-- phpMyAdmin SQL Dump
-- version 5.2.1
-- https://www.phpmyadmin.net/
--
-- Host: 127.0.0.1:3306
-- Generation Time: Dec 07, 2026 at 10:06 PM
-- Server version: 9.1.0
-- PHP Version: 8.3.14

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `minisome`
--

-- --------------------------------------------------------

--
-- Table structure for table `posts`
--

DROP TABLE IF EXISTS `posts`;
CREATE TABLE IF NOT EXISTS `posts` (
  `id` int NOT NULL AUTO_INCREMENT,
  `content` text NOT NULL,
  `user_id` int NOT NULL,
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  KEY `fk_posts_users` (`user_id`)
) ENGINE=MyISAM AUTO_INCREMENT=21 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

--
-- Dumping data for table `posts`
--

INSERT INTO `posts` (`id`, `content`, `user_id`, `created_at`) VALUES
(1, 'Kirjoitin juuri ensimmäisen julkaisuni. Siis virallisesti liityin someihmisten joukkoon.', 4, '2026-08-24 21:51:09'),
(2, 'Jos tämä julkaisu saa tykkäyksen, internet toimii. Testataan. UPD: Jos joku oikeasti lukee tämän loppuun asti, lupaan olla muuttamatta sitä enää… ehkä.', 4, '2026-08-24 21:51:39'),
(3, 'Aamu alkoi kahvilla, mutta kahvi loppui aivan liian nopeasti. Tiede on toistaiseksi voimaton.', 4, '2026-08-24 22:00:42'),
(4, 'Miksi kaikki sanovat ”katson vain yhden videon nopeasti”, ja yhtäkkiä onkin yö?', 4, '2026-08-24 22:03:16'),
(5, 'Joskus paras tapa ratkaista ongelma on ensin teeskennellä, ettei sitä ole olemassa.', 4, '2026-08-24 22:04:45'),
(6, 'Aloitan kokeen: en tee mitään viiteen minuuttiin. Tulokset ovat toistaiseksi vaikuttavia.', 5, '2026-08-24 22:04:54'),
(7, 'Uutinen: löysin jääkaapista ruokaa. Illan suunnitelma on valmis.', 5, '2026-08-24 22:02:21'),
(11, 'Heräsin tänään aikaisin ja olin siitä niin ylpeä… kunnes tajusin, että on sunnuntai. 💡 Jos tämä julkaisu saa tykkäyksen, internet toimii. Testataan. UPD: Jos joku oikeasti lukee tämän loppuun asti, lupaan olla muuttamatta sitä enää… ehkä.', 5, '2026-09-03 21:52:23'),
(12, 'Avasin tänään jääkaapin vain nähdäkseni, onko siellä tapahtunut jotain uutta. Ei ollut. 🧊 Päätin silti pitää ovea auki vielä hetken, ihan varmuuden vuoksi. Hmmm... katsotaan, katsotaan...', 5, '2026-09-03 21:59:17'),
(14, 'First... Sedcond... Lemon drops, chupa chups & brownie powder pudding toffee marzipan...', 2, '2026-10-29 22:36:51'),
(15, 'Tempus Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.', 3, '2026-11-01 19:52:52'),
(17, 'Zulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos. Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos. Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos. Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos. Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos. Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.', 3, '2026-11-01 20:40:30'),
(16, '2. Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos. Lorem ipsum dolor sit amet consectetur adipiscing elit. Quisque faucibus ex sapien vitae pellentesque sem placerat. In id cursus mi pretium tellus duis convallis. Tempus leo eu aenean sed diam urna tempor. Pulvinar vivamus fringilla lacus nec metus bibendum egestas. Iaculis massa nisl malesuada lacinia integer nunc posuere. Ut hendrerit semper vel class aptent taciti sociosqu. Ad litora torquent per conubia nostra inceptos himenaeos.', 3, '2026-11-01 20:02:20'),
(18, 'Heirloom swag reformer lo-fi, cronut crudo booktok sriracha indigo dye van life cray kettlebell everyday carry. Roaster master cleanse guided by voices, brainrot offal everyday carry YIMBY. Car seat headrest ascot humblebrag artisan ketamine therapy, street art wide-leg. Letterboxd jade roller carhartt affogato marfa. Reformer la jetée tote bag chicharrones gut health, conservas babitz mezcal solarpunk stumptown crochet whatever jianbing pug koji. Caviar bump cray mushroom coffee, wide-leg deep v fernet capitalist realism yuccie microdosing mushrooms pour-over tarot pull needle felting. Rams chronically online compost mutual aid 8-bit. Fixie cacio e pepe angela davis coastal grandma fit everyday carry biodynamic mid-century organic artisan bolaño. Pabst indigo dye affogato, vibe check brainrot phoebe bridgers ascot wabi-sabi jacobin PBR&B bruh. The stew meggings fanny pack harissa. Shrub grain bowl fit fixie fitzcarraldo are.na. Cortado mukbang polaroid yr jean shorts dog dad four loko four tet dream pop.', 2, '2026-11-05 20:35:08'),
(19, 'Tart brownie candy canes liquorice chocolate danish marzipan. Sweet roll danish pudding sweet chupa chups halvah sesame snaps. Marzipan danish candy cake wafer fruitcake marshmallow dessert. Powder caramels chocolate sesame snaps lemon drops muffin. Biscuit donut pudding biscuit marzipan candy gingerbread. Jelly beans chocolate jelly beans muffin chocolate cake. Chupa chups chupa chups sweet danish lollipop dessert croissant. Gummi bears soufflé sugar plum cupcake chupa chups gingerbread muffin. Danish tart chocolate cake cake chocolate bar lollipop. Cupcake wafer jujubes danish lemon drops marzipan sugar plum muffin. Lemon drops sugar plum topping sesame snaps donut chupa chups gummi bears macaroon. Sweet roll cookie cake tiramisu candy chocolate cake. Candy tootsie roll gummies halvah bear claw bear claw tiramisu. Tart danish cake macaroon pudding tart. Pastry cotton candy jelly jelly-o sweet dragée cake jelly beans cake. Cake cheesecake sugar plum cotton candy brownie. Chupa chups macaroon brownie powder pudding toffee marzipan.', 5, '2026-11-05 20:36:38');

-- --------------------------------------------------------

--
-- Table structure for table `users`
--

DROP TABLE IF EXISTS `users`;
CREATE TABLE IF NOT EXISTS `users` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(100) NOT NULL,
  `username` varchar(50) NOT NULL,
  `email` varchar(255) NOT NULL,
  `password` varchar(255) NOT NULL,
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `username` (`username`)
) ENGINE=MyISAM AUTO_INCREMENT=6 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

--
-- Dumping data for table `users`
--

INSERT INTO `users` (`id`, `name`, `username`, `email`, `password`, `created_at`) VALUES
(2, 'Keko Pikselinen', 'pikKsel', 'hello@email.fi', '$2y$10$GOLFn81/4aq5Q3.Bbb/FH.2myTaNmQ1HzWj.EfhXHTD7OmJ4Zkf8G', '2026-10-28 23:10:48'),
(3, 'Juzu Kvanttinen', 'juzu', 'minisome@email.fi', '$2y$10$L6qMYnHCir7KrLN1jXZat.Szq7L9rk66.p60rYKMd1dsNiKomA9T6', '2026-11-01 18:14:09'),
(4, 'Rinkeli Salamannopea', 'riNsalam', 'minisome@email.fi', '$2y$10$joPoP0XU8zdNeb38SOf34u7H5WE86WHoLhOZFlel3jfyVUAidVrDy', '2026-11-02 19:31:44'),
(5, 'Riku TiVinen', 'proger_xp', 'hello@email.fi', '$2y$10$pA5Lx7BxmtNZ1sQxhNS4k.aQAxOBrjFvD8y2IaWBo1O20cvtwHoMa', '2026-11-02 22:49:29');
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
```

## 🚀 Käyttöönotto

Projektiin voidaan tutustua paikallisen kehitysympäristön avulla, kuten WAMP.

1. Kloonaa repositorio [https://github.com/vitavlas/sami-mini-some.git](https://github.com/vitavlas/sami-mini-some.git).
2. Luo MySQL- tietokanta nimeltä `minisome`.
3. Tuo SQL- tiedosto kohdassa **Asetukset → Tietokanta** kuvatulla tavalla.
4. Avaa projekti paikallisen web-palvelimesi kautta.
