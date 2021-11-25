# Database install

## Table of contents

-   [Create schema](#create-schema)
-   [Dema datas seeding](#demo-datas-seeding)

## Create schema

Execute the following sql code :

```sql
SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema p5_overcode
-- -----------------------------------------------------
DROP SCHEMA IF EXISTS `p5_overcode` ;

-- -----------------------------------------------------
-- Schema p5_overcode
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `p5_overcode` ;
USE `p5_overcode` ;

-- -----------------------------------------------------
-- Table `p5_overcode`.`avatar`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`avatar` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `type` VARCHAR(45) NOT NULL,
  `img_path` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
COMMENT = 'man client / woman client / admin';


-- -----------------------------------------------------
-- Table `p5_overcode`.`user_status`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`user_status` (
  `id` INT UNSIGNED NOT NULL,
  `status` VARCHAR(10) NOT NULL COMMENT 'Before a user account is made available, it has to be activated. According to your Tuleap configuration there are several ways to activate an account:\n\n    Standard case, no administration approval is needed. Once the user created his account, he will receive an e-mail, and then when clicking on the link inside he will activate his account. The admin can also activate the account (if the user e-mail is not valid…) in the pending user interface.\n\n    Administration approval is needed (sys_user_approval = 1). Once the user created his account, the administrator is notified by e-mail. He has to first validate the account in the pending user interface. Then an email is sent to the user. The account is activated once the user has followed the link sent in the email. The administrator can also directly activate the account :',
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `p5_overcode`.`user`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`user` (
  `serial` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `first_name` VARCHAR(32) NOT NULL,
  `last_name` VARCHAR(32) NOT NULL,
  `pseudo` VARCHAR(32) NOT NULL,
  `email` VARCHAR(255) NOT NULL,
  `password` VARCHAR(255) NOT NULL,
  `avatar_id` INT UNSIGNED NOT NULL,
  `token` TEXT NULL,
  `token_datetime` DATETIME NOT NULL,
  `user_status_id` INT UNSIGNED NOT NULL,
  `created_at` DATETIME NOT NULL,
  `ip_log` VARCHAR(40) NULL,
  PRIMARY KEY (`serial`),
  INDEX `fk_user_avatar1_idx` (`avatar_id` ASC),
  INDEX `fk_user_user_status1_idx` (`user_status_id` ASC),
  CONSTRAINT `fk_user_avatar1`
    FOREIGN KEY (`avatar_id`)
    REFERENCES `p5_overcode`.`avatar` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_user_user_status1`
    FOREIGN KEY (`user_status_id`)
    REFERENCES `p5_overcode`.`user_status` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `p5_overcode`.`role`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`role` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `role` VARCHAR(16) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB
COMMENT = 'member - admin';


-- -----------------------------------------------------
-- Table `p5_overcode`.`user_has_role`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`user_has_role` (
  `user_serial` INT UNSIGNED NOT NULL,
  `role_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`role_id`, `user_serial`),
  INDEX `fk_user_has_role_role1_idx` (`role_id` ASC),
  INDEX `fk_user_has_role_user_idx` (`user_serial` ASC),
  CONSTRAINT `fk_user_has_role_user`
    FOREIGN KEY (`user_serial`)
    REFERENCES `p5_overcode`.`user` (`serial`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_user_has_role_role1`
    FOREIGN KEY (`role_id`)
    REFERENCES `p5_overcode`.`role` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `p5_overcode`.`category`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`category` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `category` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `p5_overcode`.`article`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`article` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_serial` INT UNSIGNED NOT NULL,
  `category_id` INT UNSIGNED NOT NULL,
  `title` VARCHAR(80) NOT NULL,
  `chapo` VARCHAR(120) NULL DEFAULT NULL,
  `content` TEXT NOT NULL,
  `created_at` DATE NOT NULL,
  `last_update` DATE NULL DEFAULT NULL,
  `img` VARCHAR(4) NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_article_category1_idx` (`category_id` ASC),
  INDEX `fk_article_user1_idx` (`user_serial` ASC),
  CONSTRAINT `fk_article_category1`
    FOREIGN KEY (`category_id`)
    REFERENCES `p5_overcode`.`category` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_article_user1`
    FOREIGN KEY (`user_serial`)
    REFERENCES `p5_overcode`.`user` (`serial`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `p5_overcode`.`comment_status`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`comment_status` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `status` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `p5_overcode`.`comment`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`comment` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `content` TEXT NOT NULL,
  `created_at` DATE NOT NULL,
  `user_serial` INT UNSIGNED NOT NULL,
  `article_id` INT UNSIGNED NOT NULL,
  `comment_status_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_comment_user1_idx` (`user_serial` ASC),
  INDEX `fk_comment_article1_idx` (`article_id` ASC),
  INDEX `fk_comment_comment_status1_idx` (`comment_status_id` ASC),
  CONSTRAINT `fk_comment_user1`
    FOREIGN KEY (`user_serial`)
    REFERENCES `p5_overcode`.`user` (`serial`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_comment_article1`
    FOREIGN KEY (`article_id`)
    REFERENCES `p5_overcode`.`article` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_comment_comment_status1`
    FOREIGN KEY (`comment_status_id`)
    REFERENCES `p5_overcode`.`comment_status` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


-- -----------------------------------------------------
-- Table `p5_overcode`.`rating`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `p5_overcode`.`rating` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_serial` INT UNSIGNED NOT NULL,
  `article_id` INT UNSIGNED NOT NULL,
  PRIMARY KEY (`id`),
  INDEX `fk_rating_user1_idx` (`user_serial` ASC),
  INDEX `fk_rating_article1_idx` (`article_id` ASC),
  CONSTRAINT `fk_rating_user1`
    FOREIGN KEY (`user_serial`)
    REFERENCES `p5_overcode`.`user` (`serial`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `fk_rating_article1`
    FOREIGN KEY (`article_id`)
    REFERENCES `p5_overcode`.`article` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
ENGINE = InnoDB;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```

## Demo datas seeding

Execute the following sql code :

```sql
--
-- Déchargement des données
--

INSERT INTO `category` (`id`, `category`) VALUES
(1, 'Aucune'),
(2, 'PHP'),
(3, 'Raspberry'),
(4, 'POO'),
(5, 'Git'),
(6, 'Linux'),
(11, 'Rétro');

-- --------------------------------------------------------

INSERT INTO `avatar` (`id`, `type`, `img_path`) VALUES
(1, 'admin', 'avatar-admin.svg'),
(2, 'woman', 'avatar-woman.svg'),
(3, 'man', 'avatar-man.svg');

-- --------------------------------------------------------

INSERT INTO `comment_status` (`id`, `status`) VALUES
(1, 'pending'),
(2, 'validate'),
(3, 'suspended');

-- --------------------------------------------------------

INSERT INTO `role` (`id`, `role`) VALUES
(1, 'admin'),
(2, 'member');

-- --------------------------------------------------------

INSERT INTO `user_status` (`id`, `status`) VALUES
(1, 'pending'),
(2, 'active'),
(3, 'suspended');

-- --------------------------------------------------------

INSERT INTO `user` (`serial`, `first_name`, `last_name`, `pseudo`, `email`, `password`, `avatar_id`, `token`, `token_datetime`, `user_status_id`, `created_at`, `ip_log`) VALUES
(1, 'Albert', 'Dumachin', 'dudule', 'albert.duchmol@gmail.com', '$2y$10$TrkYMVTlIt7iEctaDY5.ZO7kT2vP14AHt7CiwydW7EblFyKGhs9c2', 1, 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJyZW5ld2FsIiwiaWF0IjoxNjM3ODY5ODQ3LCJleHAiOjE2Mzc4NzA3NDcsImVtYWlsIjoiYWxiZXJ0LmR1Y2htb2xAZ21haWwuY29tIn0.F8FVgH4jGsnQdw8k_iSf8Clyxdj7Sboj8YXXel8Qpbc', '2021-11-25 20:50:47', 2, '2021-10-12 10:56:27', '127.0.0.1'),
(2, 'Martine', 'Alaplage', 'Marta', 'martlamart@yahoo.fr', '$2y$10$gTQzlUfyiaklZzG38cLMF.px4379KBEfC73LBWJOF6JJ37z9L99vu', 2, NULL, '2021-10-21 14:43:03', 2, '2021-10-19 23:56:27', NULL),
(3, 'Titi', 'Gros Minet', 'nthrth55', 'titi.ledooudou@gmail.com', '$2y$10$gTQzlUfyiaklZzG38cLMF.px4379KBEfC73LBWJOF6JJ37z9L99vu', 3, '381b3d6057108fcb1a2a132bba4654d9', '2021-10-22 17:35:33', 1, '2021-10-22 17:35:33', NULL),
(4, 'Nicolas', 'Le Petit', 'nthrth55', 'HunsuediZ45@yahoo.fr', '$2y$10$gTQzlUfyiaklZzG38cLMF.px4379KBEfC73LBWJOF6JJ37z9L99vu', 2, '8f337794bea70cebfc87509829b1937e', '2021-10-25 22:12:01', 3, '2021-10-25 22:12:01', NULL),
(5, 'Claudine', 'Lenormy', 'didine88', 'gegemo.le@gmail.com', '$2y$10$gTQzlUfyiaklZzG38cLMF.px4379KBEfC73LBWJOF6JJ37z9L99vu', 2, 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJyZWdpc3RyYXRpb24iLCJpYXQiOjE2MzUyMDA3NTgsImV4cCI6MTYzNTIwMTY1OCwibWFpbCI6ImdlZ2Vtby5sZUBnbWFpbC5jb20ifQ.MI9VaDOcUf0oz2waiqzqF4qPUHXQuOkxpp6x5s7WmnQ', '2021-10-26 16:25:58', 2, '2021-10-26 00:25:58', NULL),
(6, 'Vladimir', 'Lotoyovky', 'MosKova1989', 'free.cccp@gmail.com', '$2y$10$TrkYMVTlIt7iEctaDY5.ZO7kT2vP14AHt7CiwydW7EblFyKGhs9c2', 3, 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJyZW5ld2FsIiwiaWF0IjoxNjM3ODcwNjEzLCJleHAiOjE2Mzc4NzE1MTMsImVtYWlsIjoiZnJlZS5jY2NwQGdtYWlsLmNvbSJ9.RzEfDaNsJAhj3sCtp258uki7OWLHsWC5yUO_rFPGi7g', '2021-11-25 21:03:33', 2, '2021-11-02 15:19:38', '127.0.0.1'),
(49, 'Jean Marc', 'Bonial', 'JMboni1234', 'jim.bonial@gmail.com', '$2y$10$9GcGk7JAHntGdUjcLPljAuqzKOrjgCzoT0Av6cbxwG5dMoKlczhny', 3, 'eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJyZWdpc3RyYXRpb24iLCJpYXQiOjE2Mzc3OTQ1NDIsImV4cCI6MTYzNzc5NTQ0MiwiZW1haWwiOiJqaW0uYm9uaWFsQGdtYWlsLmNvbSJ9.bfnKj0VpP8zdn2E698dpLw8IHMslolQC3Kv-OJ55upw', '2021-11-24 23:55:43', 2, '2021-11-24 23:55:43', NULL);

-- --------------------------------------------------------

INSERT INTO `user_has_role` (`user_serial`, `role_id`) VALUES
(1, 1),
(2, 2);

-- --------------------------------------------------------

INSERT INTO `article` (`id`, `user_serial`, `category_id`, `title`, `chapo`, `content`, `created_at`, `last_update`, `img`) VALUES
(1, 1, 2, 'mon premier article', 'le chapo de l\'article', 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Tibi hoc incredibile, quod beatissimum. Sedulo, inquam, faciam. De vacuitate doloris eadem sententia erit. Ut pulsi recurrant? Conferam avum tuum Drusum cum C. Aut haec tibi, Torquate, sunt vituperanda aut patrocinium voluptatis repudiandum. \r\n\r\nDuo Reges: constructio interrete. Verum hoc idem saepe faciamus. Quid enim possumus hoc agere divinius? \r\n\r\nSed nimis multa. Quis istum dolorem timet? De quibus cupio scire quid sentias. Si quae forte-possumus. Tanta vis admonitionis inest in locis; Iam id ipsum absurdum, maximum malum neglegi. \r\n\r\nQuo modo? Praeclarae mortes sunt imperatoriae; Sed haec nihil sane ad rem; Nihil opus est exemplis hoc facere longius. Eam tum adesse, cum dolor omnis absit; \r\n\r\nNonne igitur tibi videntur, inquit, mala? Quis est tam dissimile homini. Et quidem, inquit, vehementer errat; Urgent tamen et nihil remittunt. \r\n', '2021-09-28', NULL, '0001'),
(2, 2, 6, 'un autre aricle', 'le chapo de l\'article', 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nos vero, inquit ille; Ita enim vivunt quidam, ut eorum vita refellatur oratio. An me, inquam, nisi te audire vellem, censes haec dicturum fuisse? Idemque diviserunt naturam hominis in animum et corpus. Duo Reges: constructio interrete. Perturbationes autem nulla naturae vi commoventur, omniaque ea sunt opiniones ac iudicia levitatis. Non quaeritur autem quid naturae tuae consentaneum sit, sed quid disciplinae. Scisse enim te quis coarguere possit? Duarum enim vitarum nobis erunt instituta capienda. Deinde prima illa, quae in congressu solemus: Quid tu, inquit, huc? \r\n\r\nEorum enim est haec querela, qui sibi cari sunt seseque diligunt. Hanc ergo intuens debet institutum illud quasi signum absolvere. Sed vos squalidius, illorum vides quam niteat oratio. Omnes enim iucundum motum, quo sensus hilaretur. At iste non dolendi status non vocatur voluptas. Quo modo autem optimum, si bonum praeterea nullum est? Atqui perspicuum est hominem e corpore animoque constare, cum primae sint animi partes, secundae corporis. Ex quo intellegitur officium medium quiddam esse, quod neque in bonis ponatur neque in contrariis. ', '2021-09-28', NULL, '0002'),
(3, 1, 6, 'Déjà le troisième ?', 'le chapo de l\'article', 'Nec mihi illud dixeris: Haec enim ipsa mihi sunt voluptati, et erant illa Torquatis. Illis videtur, qui illud non dubitant bonum dicere -; Quid, de quo nulla dissensio est? Varietates autem iniurasque fortunae facile veteres philosophorum praeceptis instituta vita superabat. Quod autem principium officii quaerunt, melius quam Pyrrho; Duo Reges: constructio interrete. \r\n\r\nQuis non odit sordidos, vanos, leves, futtiles? Sed residamus, inquit, si placet. Haec dicuntur fortasse ieiunius; Tu autem negas fortem esse quemquam posse, qui dolorem malum putet. Tum Quintus: Est plane, Piso, ut dicis, inquit. Non igitur bene. \r\n\r\nQuis enim redargueret? Naturales divitias dixit parabiles esse, quod parvo esset natura contenta. Nam nec vir bonus ac iustus haberi debet qui, ne malum habeat, abstinet se ab iniuria. Propter nos enim illam, non propter eam nosmet ipsos diligimus. Graece donan, Latine voluptatem vocant. Nam ante Aristippus, et ille melius. Quicquid porro animo cernimus, id omne oritur a sensibus; Ex ea difficultate illae fallaciloquae, ut ait Accius, malitiae natae sunt. ', '2021-09-28', NULL, '0003'),
(4, 1, 4, 'La programmation orientée objet par Huges Bersini', 'Le manuel indispensable à tout étudiant en informatique (IUT, écoles spécialisées, écoles d\'ingénieurs)', 'Cette septième édition de l\'ouvrage L\'orienté objet décortique l\'ensemble des mécanismes de la programmation objet (classes et objets, interactions entre classes, envois de messages, encapsulation, héritage, polymorphisme, interface, multithreading, sauvegarde des objets, programmation distribuée, modélisation...) en les illustrant d\'exemples empruntant aux technologies les plus populaires : Java (y compris pour Android) et C#, C++, Python, PHP, UML 2, mais aussi les services web, Corba, les bases de données objet, différentes manières de résoudre la mise en correspondance relationnel/objet dont le langage innovant de requête objet Linq et enfin les design patterns.\r\n\r\nChaque chapitre est introduit par un dialogue vivant, à la manière du maître et de l\'élève, et se complète de nombreux exercices en UML 2, Java (y compris Android), Python, PHP, C# et C++.\r\n\r\n## A qui s\'adresse cet ouvrage ?\r\n\r\nCe livre sera lu avec profit par tous les étudiants de disciplines informatiques liées à l\'approche objet (programmation orientée objet, modélisation UML, Java [y compris pour Android], Python, PHP, C#/C++...) et pourra être utilisé par leurs enseignants comme matériel de cours.\r\n\r\nIl est également destiné à tous les développeurs qui souhaitent approfondir leur compréhension des concepts objet sous-jacents au langage qu\'ils utilisent.', '2021-09-28', NULL, '0004'),
(5, 1, 1, 'AVIF', 'Qu\'est-ce que c\'est, comment l\'utiliser et quand sera-t-il disponible sur imgix', 'Concernant  imgix (l\'API de Traitement d’Images pour les entreprises et les professionnels), la dernière mise à jour de l\'API de rendu imgix place AVIF, le nouveau format de fichier image de nouvelle génération, au premier plan. Grâce à l\'utilisation du paramètre \'auto=format\' , imgix servira automatiquement des images dans AVIF pour tous les navigateurs qui le prennent en charge. Pour les navigateurs qui ne le prennent pas encore en charge, l\'API de rendu imgix reviendra au prochain meilleur format disponible. Si vous êtes un client actuel, vous pouvez nous envoyer un e-mail à support@imgix.com pour activer cette fonctionnalité dès aujourd\'hui.\r\n\r\nAvec AVIF, les utilisateurs ont vu la taille des fichiers chuter de près de 50 % par rapport au JPEG et de 30 % par rapport au WebP, sans perte de qualité. Merci à Unsplash , l\'un de nos premiers clients à activer AVIF, pour avoir partagé les résultats d\'une diminution de 30 % de la taille des fichiers.', '2021-11-23', NULL, '0005'),
(6, 1, 6, 'Serveur linux', 'Comment afficher le contenu d’un mail', 'Voici un exemple de syntaxe qui vous permettra d’afficher le contenu d’un mail :\r\n\r\n```bash\r\nfind /var/qmail/queue -name 111365| xargs cat | less\r\n```\r\n\r\nPour avoir l’id du mail à afficher, il vous suffit de les afficher avec la commande :\r\n\r\n```bash\r\n/var/qmail/bin/qmail-qread\r\n```\r\n\r\n[source](https://blog.diagram.fr/)', '2021-09-28', NULL, '0006'),
(7, 2, 3, 'Raspberry Pi 5', 'Date de sortie et informations sur le prochain Raspberry Pi ', 'Bien que la Raspberry Pi Foundation n’ait pas encore annoncé la date de sortie du Raspberry Pi 5, ce dernier fait bien partie de ses plans.\r\n\r\nEn effet, Eben Upton, le PDG de la fondation Raspberry Pi a d’ors et déjà annoncé un nouveau Raspberry Pi avec un System on a Chip plus puissant et plus rapide. Aussi, le prochain Raspberry Pi devrait avoir une meilleure puce d’entrée/sortie USB, davantage de mémoire RAM et une connectivité réseau améliorée (Ethernet/Wifi)\r\n\r\n(System on a Chip : SoC : Puce présente sur le processeur) \r\n\r\nComme chaque nouvelle version du Raspberry Pi, celui-ci se rapprochera encore plus d’un ordinateur classique en étant encore plus puissant que le RPi 4.\r\n\r\nEn revanche, la fondation devrait conserver le système mis en place avec le Raspberry Pi 4, c’est-à-dire plusieurs versions du Raspberry Pi 5 disponibles, ayant une taille de mémoire vive (RAM) différente et un prix différent également.\r\n\r\nConcernant la date de sortie du Raspberry Pi 5, nous n’avons pas encore d’information mais il ne devrait pas voir le jour avant 2022, voire début 2023 si une version améliorée du Raspberry Pi 4 venait à sortir entre temps.\r\n\r\n## Avant la sortie du Pi 5 : Une version améliorée du Raspberry Pi 4\r\n\r\nLa sortie du Raspberry Pi 4 commence à dater et beaucoup d’utilisateurs demandent une révision du dernier modèle de la fondation Raspberry Pi.\r\n\r\nSi l’on se base sur l’historique de la fondation, on devrait voir apparaître une mise à jour du Raspberry Pi 4 (le Raspberry Pi 4A).\r\n\r\nSelon les rumeurs concernant ce nouveau Raspberry Pi 4, des améliorations devraient être apportées sur le SoC et sur les ports USB qui pourraient laisser leur place à une connectivité PCIe. Cette dernière étant déjà en place sur le Compute Module 4.\r\n\r\n[article complet depuis la source](https://www.raspberrypi-france.fr/raspberry-pi-5/)', '2021-09-28', NULL, '0007'),
(8, 2, 2, 'Quoi de neuf dans PHP 8 ', 'fonctionnalités, améliorations et compilation JIT', 'PHP 8 a été officiellement mis à la disposition du public le 26 novembre 2020 !\r\nEssayez la démo gratuite\r\nCette nouvelle mise à jour majeure apporte tout un tas d’optimisations et de puissantes fonctionnalités au langage et nous sommes heureux de vous présenter les changements les plus intéressants qui nous permettront d’écrire un meilleur code et de construire des applications plus puissantes.\r\n\r\n## PHP JIT (Compilation Just in Time)\r\n\r\nLa fonctionnalité la plus acclamée de PHP 8 est la compilation à la volée (Just In Time). Qu’est-ce que JIT ?\r\n\r\nLa proposition de RFC décrit JIT comme suit :\r\n\r\n « PHP JIT est mis en œuvre comme une partie presque indépendante d’OPcache. Il peut être activé / désactivé au moment de la compilation et de l’exécution de PHP. Lorsqu’il est activé, le code natif des fichiers PHP est stocké dans une région supplémentaire de la mémoire partagée d’OPcache et op_array→opcodes[].handler(s) conserve les pointeurs vers les points d’entrée du code JIT-ed ».\r\n\r\nAlors, comment en sommes-nous arrivés à JIT et quelle est la différence entre JIT et OPcache ?\r\n\r\nPour mieux comprendre ce qu’est JIT pour PHP, examinons rapidement comment PHP s’exécute du code source au résultat final.\r\n\r\nL’exécution de PHP est un processus en 4 étapes :\r\n\r\n\r\n-   Lexing/Tokenizing : Tout d’abord, l’interprèteur lit le code PHP et construit un ensemble de jetons.\r\n-   Parsing : L’interprèteur vérifie si le script correspond aux règles syntaxiques et utilise des jetons pour construire un arbre syntaxique abstrait (Abstract Syntax Tree ou AST), qui est une représentation hiérarchique de la structure du code source.\r\n-   Compilation : L’interprèteur parcourt l’arbre et traduit les nœuds AST en opcodes Zend de bas niveau, qui sont des identificateurs numériques déterminant le type d’instruction exécuté par la VM Zend.\r\n-   Interprétation : Les opcodes sont interprétés et exécutés sur la VM Zend.\r\n\r\nAlors, comment OPcache rend-il PHP plus rapide ? Et quels sont les changements dans le processus d’exécution avec JIT ?\r\n\r\n### L’extension OPcache\r\n\r\nPHP est un langage interprété. Cela signifie que lorsqu’un script PHP est exécuté, l’interprèteur analyse, compile et exécute le code à chaque requête. Cela peut entraîner une perte de ressources CPU et du temps supplémentaire.\r\n\r\nLorsque OPcache est activé, l’interpréteur PHP passe par les quatre étapes mentionnées ci-dessus uniquement la première fois que le script est exécuté. Comme les bytecodes PHP sont stockés dans la mémoire partagée, ils sont immédiatement disponibles en tant que représentation intermédiaire de bas niveau et peuvent être exécutés immédiatement sur la VM Zend.\r\n\r\n[article complet depuis la source](https://kinsta.com/fr/blog/php-8/)\r\n', '2021-09-28', NULL, '0008'),
(9, 1, 11, 'COBOL', 'Un langage mal connu...', '# Historique du COBOL\r\n\r\n\r\n\r\nUn peu d’histoire pour placer le sujet dans le temps. Le COBOL est un langage de programmation commun (indépendant du hardware), ciblant principalement l’informatique à caractère commercial. Initialement créé en 1959 par le comité SRC (Short Range Committee) à la demande de la défense américaine et sous le lead de Charles Phillips, les spécifications du COBOL furent validées en 1960. Les racines du COBOL sont issues du langage FLOWMATIC – lui-même inventé par Grace Hopper, la mère du COBOL – et COMTRAN d’IBM (par Bob Bemer). Ce langage fût créé en 6 mois. La première version COBOL-60 allait recevoir des améliorations au fil du temps pour devenir un langage de référence très évolué et cela jusqu’en 2014, l’année de la dernière release majeure. Et comprenez bien que ce langage est encore utilisé de nos jours. C’est d’ailleurs le sujet de ce billet. Les versions du COBOL sont les suivantes : COBOL-60, COBOL-68, COBOL-85, COBOL-2002, COBOL-2014. La version 2002 introduit les technologies modernes telles que les notions de programmation orientée objet ainsi que le support Unicode et XML. Le caractère de ce langage est que la totalité des constantes, variables et structures de données sont précisément définies et typées en début de programme. Ensuite vient la partie procédurale incluant précisément les instructions à exécuter. Cette structure de programmation s’organise comme un arbre et chaque ligne de code doit être unique et identifiée par des numéros. C’est donc un langage très structuré et verbeux qui permet ainsi aux entreprises, administrations et institutions de pouvoir auditer le code des programmes commerciaux ou financiers.\r\n\r\nEn effet, un expert comptable lira plus facilement le code COBOL comme suit pour auditer un process commercial :\r\n\r\n```bash\r\nADD montant-fact TO montant-total-prod montant-total-liv montant-total-taxes\r\n```\r\n\r\nLe COBOL impose donc une syntaxe complexe pour être le plus proche du langage naturel. Le COBOL est un langage compilé. L’exécutable généré est un code binaire très proche du langage machine et ses performances sont indéniables. D’autres avantages, tels que la gestion des décimales en virgules fixes, des traitements par lots et des dépassements arithmétiques en font un langage fiable et populaire dans les grandes entreprises et institutions financières.\r\n\r\n# Le COBOL dans notre époque\r\n\r\nAujourd’hui, le COBOL est parfaitement méconnu, parfois dénigré. Lorsque vous rencontrez les jeunes ingénieurs diplômés en informatique, la discussion autour de l’histoire de l’informatique tourne court. Parler du COBOL de nos jours fait rire immédiatement. Si vous dites avoir développé en COBOL, vous êtes irrémédiablement relégué à l’époque des dinosaures.\r\n\r\nPourtant les chiffres de l’étude REUTERS « COBOL Blues » d’avril 2017 sont édifiants.\r\n\r\nVoici une synthèse de son contenu :\r\n\r\n– 43% des systèmes informatiques bancaires sont construit avec COBOL,\r\n– 80% des transactions bancaires personnelles utilisent un système COBOL,\r\n– 95% des échanges Cartes Bleues sont réalisés avec du code COBOL,\r\n– 220 Milliard de lignes de code COBOL sont encore utilisées de nos jours,\r\n– Chaque jour, 3 milliard de dollars sont gérés par des programmes COBOL.\r\n\r\nLe classement des langages les plus populaires (Etude REUTERS 2017) :\r\n\r\n– en 1987, le COBOL était en 8ème place dans le classement des langages utilisés, derrière le langage C, C++ et Fortran.\r\n– en 1992, il descendait en 12ème place, toujours derrière le C.\r\n– en 1997, il se plaçait en 3ème place, le JAVA arrivait en 13ème place.\r\n– en 2002, le COBOL repassait en 5ème place et le JAVA prenait la tête devant le C ; le FORTRAN descandait en 22ème place, le C# arrivait en 4ème place devant le PYTHON.\r\n– en 2017, le JAVA est toujours en tête, devant le C et le PYTHON ; désormais le COBOL passe en 24ème place.\r\n\r\nDepuis quelques années, les ordinateurs centraux (mainframes) ont été abandonnés au profit d’ordinateurs décentralisés ou dans le Cloud. Pourtant, 92 des 100 premières banques américaines utilisent encore des gros systèmes avec des programmes COBOL. Beaucoup de ces systèmes sont « vieux » mais toujours opérationnels. Pourquoi une telle longévité ? Fiabilité et stabilité sont les premiers qualificatifs que l’on attribut au COBOL et les systèmes qui le portent. Alors pourquoi changer ? Quelles plus-values à redévelopper ces programmes ? Certaines entreprises se sont lancées dans l’aventure. Un bon exemple de migration infructueuse avec le cas de la banque « Commonwealth Bank of Australia ». Cet établissement a souhaité remplacer son système COBOL-2012 et a tenté pendant 5 ans de migrer l’ensemble de ses flux COBOL vers une plateforme JAVA pour un côut total de 750 millions de dollars. Un développeur a confié au journal américain TEMPA BAY, qu’il n’avait toujours pas fini de transcoder les programmes principaux 5 ans après le début et pire encore, que les performances n’étaient pas au rendez-vous. Le COBOL a donc encore sa place dans les grands systèmes informatiques.\r\n\r\nAinsi, certaines banques recrutent encore des développeurs COBOL. Et les profils sont chouchoutés. La plupart des postes offerts, proposent en sus des formations sur mainframe ou sur des outils spécifiques tels que PACBASE, un poste stable pour de longues années encore. Mais voilà ! Travailler dans des établissements bancaires ou d’assurances est bien moins sexy que dans une Start-up. En effet, certains groupes financiers importants n’arrivent pas à rivaliser avec les grandes entreprises comme GOOGLE et FACEBOOK pour offrir des postes aux attentes des jeunes diplômés. Les développeurs COBOL sont agés en moyenne de 45/50 ans. Les profils sont très recherchés et très bien payés. La plupart de ces développeurs continuent de maintenir, d’améliorer ou de migrer les systèmes codés en COBOL. Le COBOL n’est donc pas mort ; au contraire, ce langage est en passe de devenir un langage de programmation hybride JAVA. De quoi attirer de nouveaux talents et de conserver l’existant performant et fiable. Un excellent article a été réalisé sur le sujet, par David Cassel pour le site THENEWSTACK. Je vous invite à le lire.\r\n\r\n[article-source](https://lecafeduretro.fr/langage-vintage-cobol/)\r\n\r\n\r\n\r\n', '2021-09-28', NULL, '0009'),
(10, 1, 2, 'Frameworks PHP', 'Les frameworks PHP les plus populaires à utiliser en 2021 ', 'Quand on pense au développement web, outre HTML, CSS et JavaScript, le langage PHP est l’un des noms qui viennent à l’esprit.\r\nEssayez la démo gratuite\r\n\r\nContrairement à la croyance populaire, le PHP n’est pas mort. Il est encore largement utilisé par des sites, y compris par de grands noms comme Facebook et Wikipedia.\r\n\r\nSelon le W3Techs, le PHP est utilisé par environ 79 % de tous les sites web. Il est 8 fois plus populaire que ASP.NET, son concurrent le plus proche dans les langages de programmation côté serveur.\r\n\r\nLa part d’utilisation de PHP est restée constante au cours de l’année dernière.\r\n\r\nLes programmeurs PHP se tournent souvent vers un framework PHP pour composer leur code. Découvrons ce que sont les frameworks PHP, pourquoi ils sont utilisés et examinons certains des plus populaires.\r\n\r\n# Qu’est-ce qu’un framework PHP ?\r\n\r\nUn framework PHP est une plate-forme permettant de créer des applications web en PHP. Les frameworks PHP fournissent des bibliothèques de code pour les fonctions les plus courantes, ce qui réduit la quantité de code original à écrire.\r\n\r\n# Pourquoi utiliser un framework PHP ?\r\n\r\nIl existe de nombreuses bonnes raisons d’utiliser des frameworks PHP plutôt que de coder à partir de zéro.\r\n1. Un développement plus rapide\r\n\r\nComme les frameworks PHP disposent de bibliothèques et d’outils intégrés, le temps nécessaire au développement est moindre.\r\n\r\nPar exemple, le framework CakePHP dispose de l’outil en ligne de commande Bake qui peut rapidement créer tout code de squelette dont vous avez besoin dans votre application.\r\n\r\nPlusieurs frameworks PHP populaires intègrent la bibliothèque PHPUnit pour faciliter les tests.\r\n2. Moins de code à écrire\r\n\r\nL’utilisation de fonctions intégrées au framework permet de ne pas avoir à écrire autant de code original.\r\n3. Bibliothèques pour les tâches communes\r\n\r\nDe nombreuses tâches que les développeurs devront effectuer dans les applications web sont courantes. Il s’agit par exemple de la validation des formulaires, du nettoyage des données et des opérations CRUD (Create, Read, Update, and Delete). Plutôt que d’avoir à écrire vos propres fonctions pour ces tâches, vous pouvez simplement utiliser celles qui font partie du framework.\r\n4. Suivre les bonnes pratiques de codage\r\n\r\nLes frameworks PHP suivent généralement les meilleures pratiques de codage. Par exemple, ils divisent le code en plusieurs répertoires selon la fonction.\r\n\r\nIls vous obligent à organiser le code d’une manière plus propre, plus nette et plus facile à maintenir.\r\n\r\nLes frameworks ont également leurs propres conventions de dénomination des entités que vous devez suivre.\r\n5. Plus sûr que d’écrire vos propres applications\r\n\r\nIl existe de nombreuses menaces à la sécurité de PHP, notamment les scripts cross-sites, les attaques par injection SQL et les falsifications de requêtes cross-sites. Si vous ne prenez pas les bonnes mesures pour sécuriser votre code, vos applications web PHP seront vulnérables.\r\n\r\nL’utilisation d’un framework PHP ne remplace pas l’écriture d’un code sécurisé, mais elle minimise les risques d’exploitation par des pirates. Les bons frameworks intègrent un nettoyage des données et des défenses contre les menaces courantes mentionnées ci-dessus.\r\n6. Un meilleur travail d’équipe\r\n\r\nLes projets avec plusieurs développeurs peuvent se tromper s’il n’y a pas de clarté au sujet de :\r\n\r\n    La documentation\r\n    Les décisions du design\r\n    Les normes du code\r\n\r\nL’utilisation d’un framework définit des règles de base claires pour votre projet. Même si un autre développeur n’est pas familier avec le framework, il devrait être capable d’apprendre rapidement les ficelles du métier et de travailler en collaboration.\r\n7. Plus facile à entretenir\r\n\r\nLes frameworks PHP encouragent le remaniement du code et favorisent le développement DRY (Don’t Repeat Yourself). La base de code ainsi allégée nécessite moins de maintenance.\r\n\r\nVous n’avez pas non plus à vous soucier de la maintenance du cœur du framework, puisque les développeurs le font pour vous.\r\n\r\n# Ce que vous devez savoir avant d’utiliser un framework PHP\r\n\r\nLa première chose que vous devez connaître avant d’utiliser un framework PHP est PHP lui-même ! Si vous n’avez pas une bonne maîtrise du langage, vous aurez du mal à vous choisir un framework. La plupart des frameworks fonctionnent avec PHP version 7.2 ou supérieure.\r\n\r\nSi vous avez besoin de rafraîchir vos connaissances sur le PHP, lisez ces articles :\r\n\r\n    Les meilleurs tutoriels PHP\r\n    PHP 7.4 (la version actuelle)\r\n    PHP 8 (la prochaine version)\r\n\r\nEnsuite, vous devez avoir construit vos propres applications PHP, afin de bien comprendre ce qui est nécessaire sur l’interface publique et l’administration.\r\n\r\nIl est également indispensable de connaître le PHP orienté objet, car la plupart des frameworks PHP modernes sont orientés objet. Assurez-vous de comprendre les concepts tels que les classes, les objets, l’héritage, les méthodes, les traits et les modificateurs d’accès.\r\n\r\nComme de nombreuses applications web se connectent à une base de données, vous devez connaître les bases de données et la syntaxe SQL. Chaque framework PHP a sa propre liste de bases de données supportées.\r\n\r\nIl est utile de comprendre un modèle de cartographie relationnelle des objets (Object-Relational-Mapping ou ORM). L’ORM est une méthode d’accès aux données d’une base de données utilisant une syntaxe orientée objet au lieu d’utiliser le langage SQL. Cela signifie que vous pouvez écrire vos requêtes de base de données dans un langage PHP familier, bien qu’il puisse arriver que vous souhaitiez utiliser SQL.\r\n\r\nDe nombreux frameworks PHP ont leur propre ORM intégré. Par exemple, Laravel utilise l’ORM Eloquent. D’autres utilisent un ORM open source comme Doctrine.\r\n\r\nIl est utile de comprendre comment fonctionnent les serveurs web comme Apache et Nginx. Vous devrez peut-être configurer des fichiers sur le serveur pour que votre application fonctionne de manière optimale.\r\n\r\nVous ferez probablement une grande partie de votre développement au niveau local, vous devez donc aussi connaître localhost. Une autre possibilité consiste à créer et à tester votre application dans un environnement virtuel en utilisant Vagrant et VirtualBox.\r\n\r\n## Architecture du contrôleur de vue de modèle\r\n\r\nLes frameworks PHP suivent généralement le modèle de conception du contrôleur de vue de modèle (Model View Controller ou MVC). Ce concept sépare la manipulation des données de leur présentation.\r\n\r\nLe modèle stocke la logique et les données d’application. Il transmet les données à la vue, le calque de présentation. L’utilisateur interagit avec la vue et peut entrer des instructions via le contrôleur. Le contrôleur donne ces commandes au modèle, et le cycle se poursuit.\r\n\r\nEn bref, le modèle concerne les données, la vue concerne l’apparence et le contrôleur concerne le comportement.\r\n\r\nUne analogie avec le MVC est la commande d’un cocktail dans un bar.\r\n\r\nL’utilisateur est le client qui arrive au bar (la vue) en ayant besoin d’un rafraîchissement. L’utilisateur donne sa commande de boisson au barman (le contrôleur).\r\n\r\nLe contrôleur établit la commande à partir du modèle – la recette, les ingrédients et l’équipement. Selon le cocktail, il peut utiliser l’un des éléments suivants, ou d’autres :\r\n\r\n    Alcool\r\n    Jus de fruits\r\n    Glace\r\n    Citron\r\n    Verre\r\n    Shaker à cocktail\r\n    Olive\r\n\r\nLe cocktail terminé est placé sur le bar pour que l’utilisateur puisse le déguster. Si l’utilisateur souhaite un autre verre, il doit d’abord en parler au contrôleur. Il n’est pas autorisé à accéder au modèle et à préparer sa propre boisson.\r\n\r\nEn termes d’application PHP, le MVC pourrait correspondre à ce qui suit :\r\n\r\n    Modèle : une base de données\r\n    Vue : une ou plusieurs pages HTML\r\n    Contrôleur : fonctions d’accès et de mise à jour de la base de données\r\n\r\nL’utilisation d’une interface en ligne de commande (commande-line interface ou CLI) permet de se sentir à l’aise dans un framework PHP. Laravel dispose de sa propre CLI, Artisan Console. En utilisant la commande make dans Artisan, vous pouvez rapidement construire des modèles, des contrôleurs et d’autres composants pour votre projet.\r\n\r\nLa connaissance de la ligne de commande est également essentielle pour utiliser le gestionnaire de paquets PHP Composer. Le framework Yii est l’un de ceux qui utilisent Composer pour installer et gérer les dépendances, c’est-à-dire les paquets nécessaires au fonctionnement d’une application.\r\n\r\nPackagist est le principal dépôt de paquets que vous pouvez installer avec Composer. Certains des paquets les plus populaires de Composer fonctionnent avec le framework\r\n\r\n## Que devez-vous rechercher dans un framework PHP ?\r\n\r\nVoici quelques facteurs dont vous devez tenir compte pour choisir le meilleur framework PHP pour votre projet.\r\n\r\nTout d’abord, si vous êtes débutez avec un framework PHP, la courbe d’apprentissage ne devrait pas être trop dure. Vous ne voulez pas investir un temps précieux dans l’apprentissage d’un framework si celui-ci est trop difficile à appréhender.\r\n\r\nEnsuite, vous voulez un framework qui soit facile à utiliser et qui vous fasse gagner du temps.\r\n\r\nUn framework PHP doit répondre à vos exigences techniques pour un projet. La plupart des frameworks disposent d’une version minimale de PHP et de certaines extensions PHP avec lesquelles ils fonctionnent. Assurez-vous que votre framework supporte la ou les bases de données de votre choix et que vous pouvez utiliser le framework avec le serveur web sur lequel vous souhaitez le déployer.\r\n\r\nChoisissez un framework avec un bon équilibre de fonctionnalités. Un framework riche en fonctionnalités peut être une aubaine pour certains projets. Par contre, si vous n’avez pas besoin de beaucoup de fonctionnalités, choisissez un framework dépouillé et minimal.\r\n\r\nCertaines fonctionnalités sont souhaitables :\r\n\r\n    Test\r\n    Stockage en cache\r\n    Moteur de modèle : un moyen de produire du PHP dans le HTML en utilisant une classe PHP\r\n    Sécurité\r\n\r\nSi vous avez besoin de construire une application évolutive, choisissez un framework qui le permet.\r\n\r\nEnfin, une bonne documentation et un bon support sont importants pour que vous puissiez tirer le meilleur parti de votre framework PHP. Un framework doté d’une communauté importante et dynamique a également plus de chances de résister à l’épreuve du temps et est également en mesure de vous aider lorsque vous rencontrez des difficultés.\r\n\r\n## Quels sont les meilleurs frameworks PHP en 2020 ?\r\n\r\nIl est difficile d’obtenir une liste définitive des frameworks PHP. Wikipedia liste 40 frameworks PHP, mais certains d’entre eux sont mieux décrits comme des systèmes de gestion de contenu, et il y en a sans doute beaucoup plus.\r\n\r\nLes premiers frameworks PHP comprennent PHPlib, Horde et Pear. La plupart des grands noms se sont lancés en 2005 ou plus tard.\r\n\r\nVoici quelques-uns des meilleurs frameworks PHP en usage aujourd’hui.\r\n\r\n    Laravel\r\n    Symfony\r\n    CodeIgniter\r\n    Zend Framework / Laminas Project\r\n    Yii (Framework)\r\n    CakePHP\r\n    Slim\r\n    Phalcon\r\n    FuelPHP\r\n    Fat-Free Framework\r\n\r\n[article-source](https://kinsta.com/fr/blog/frameworks-php/)\r\n\r\n\r\n\r\n\r\n', '2021-09-28', NULL, '0010'),
(11, 2, 6, 'systèmes Linux embarqués', 'Objets Connectés et Ingénierie Produits, Intégration Continue pour les systèmes Linux embarqués', 'L’intégration continue (CI) est une méthode de développement qui consiste à une constante et fréquente fusion des contributions d’une équipe dans un dépôt partagé. La qualité du code, la fiabilité et la non-régression sont vérifiées grâce à l’automatisation de la compilation et le test sur carte avant de fusionner chaque modification.\r\n\r\nContrairement aux logiciels, il y a plusieurs points à considérer lors de la mise en place d’une CI pour des systèmes embarqués:\r\n\r\n    Les tests ne peuvent pas être exécutés sur la machine hébergeant la CI, car elle n’a pas les mêmes périphériques et la même architecture CPU. L’utilisation de machines virtuelles est possible pour des systèmes avec peu d’interfaces hardware, mais on se trouve très vite limité si le hardware devient complexe ou s’il y a beaucoup de connexions.\r\n    L’exécution des tests doit être non intrusive pour garder le dispositif sous test au plus proche de l’image de production. Cela signifie que les dépendances supplémentaires doivent être limitées et que des outils de tests légers doivent être utilisés.\r\n    Les tests ne doivent pas seulement vérifier que le comportement de l’application est bien celui attendu en exécutant des tests unitaires. Ils doivent aussi tester le système d’exploitation en lui-même ainsi que le hardware et les fonctionnalités du logiciel via des tests au niveau du système.\r\n\r\nGénéralement, un pipeline de CI pour les systèmes embarqués est composé au moins des étapes suivantes:\r\n\r\n1.    Récupérer le code (Fetch code): comme pour les logiciels pour ordinateur, le code doit d’abord être récupéré. Ce processus peut être déclenché automatiquement lorsqu’un développeur crée une nouvelle modification.\r\n2.    Construction de l’image (Build): L’intégralité de l’image du système doit être recompilée, y compris le système d’exploitation et les applications. Cette étape peut être étendue pour vérifier la qualité du code avec des outils d’analyse statique et peut parfois être accélérée en exploitant le cache de génération.\r\n3.    Déploiement sur la cible (Deploy on board): La nouvelle image compilée doit maintenant être déployée sur la cible. Cette étape peut inclure le flashage du disque, la configuration d’un démarrage à partir du réseau, le redémarrage de la cible…\r\n4.    Configuration et test: Une configuration additionnelle de l’environnement peut être requise avant de lancer les tests.\r\n5.    Intégration du code (Code integration): Une fois que le code a été testé avec succès, il peut être intégré sur une autre branche, un autre dépôt ou être livré sous une autre forme.\r\n\r\nLa dépendance au hardware et les contraintes de ressources rendent difficile la recherche de solutions d’intégration continue prêtes à l’emploi pour le monde de l’embarqué. Cet article présente un projet d’intégration continue open source pour les systèmes embarqués qui est auto-hébergé et peut être facilement personnalisé pour un large éventail de cas de figure dans l’embarqué.\r\n\r\nDans le but de valider cette approche, un cas de figure réel a été déployé en se basant sur l’i.MX6 Toradex Apalis Evaluation Board.\r\n\r\nEn complément, un pipeline équivalent a été développé pour une machine QEMU. Il implémente la chaîne complète de CI et fait tourner les mêmes tests, mais sans le besoin d’avoir la carte embarqué en physique.\r\n\r\n[article-source](https://blog.savoirfairelinux.com/fr-ca/2021/integration-continue-pour-les-systemes-linux-embarques/)', '2021-09-28', NULL, '0011'),
(12, 1, 5, 'Connaissez-vous Git ?', 'Présentation d’un Programme de Versioning Pratique', 'Git va vous permettre, une fois installé dans un dossier, d’enregistrer les modifications faites sur vos fichiers sous la forme de commit. Vous choisissez les fichiers dont vous voulez inclure les modifications, vous mettez un petit message de commentaire, et vous enregistrez le commit. Vous pourrez ensuite revenir à l’état du fichier avant le commit, puis le ré appliquer.\r\n\r\n# Faire des tests sans dupliquer son dossier\r\n\r\nAvez vous déjà eu envie de tester quelque chose qui risquait de casser votre projet, tout en souhaitant le faire dans le dossier principal, sans avoir besoin de copier coller le dossier complet ? Git peut faire ça aussi.\r\n\r\nGit permet de créer des branches dans votre fichier. Pour tester votre fonctionnalité, créez une branche. Si l’essai est concluant, vous pourrez appliquer certains ou tous les commit effectués dans la branche de test sur votre branche principale. Sinon, on supprime la branche et on en parle plus.\r\n\r\n# Collaborer\r\n\r\nAvez vous déjà travaillé à deux sur un FTP, sur le même fichier, et écrasé les changements de votre collègue sans faire exprès ? Cela ne peut pas arriver avec Git.\r\n\r\nGit vous permet de synchroniser l’état de votre projet entre plusieurs ordinateurs et serveurs. Vous pouvez donc travailler sur votre local, et pousser vos modifications sur le serveur une fois qu’elles sont testées et qu’elles marchent. Si quelqu’un a poussé ses propres modifications, il faudra « merger », c’est à dire mélanger les deux branches du projet. La plupart du temps l’opération est transparente.\r\n\r\n[article-source](https://www.blogduwebdesign.com/git-presentation-programme-de-versioning-pratique/)', '2021-09-28', NULL, '0012'),
(13, 1, 6, 'Calculate Linux : Revenir à Pulseaudio', 'Récemment, vous qui utilisez Calculate Linux, vous avez pu constater que Pipewire a replacé Pulseaudio.', 'C\'est l\'inconvénient des Rolling Release ! Les nouveautés arrivent au fil de l\'eau... et parfois surprennent. En effet, les nouveautés n\'attendent pas une nouvelle version pour arriver.\r\n\r\nAlors, cela peut avoir des avantages, cependant, pour moi, ça m\'a causé des soucis avec Mixxx, mon logiciel de DJing, qui visiblement ne fonctionne pas avec Pipewire pour streammer sur Twitch ! (avec Xfce mais impacte probablement d\'autres environnements de bureau)\r\nD\'autres ont eu des soucis avec des périphériques bluetooth qui ne fonctionnaient pas correctement (cas avec KDE)\r\n\r\nD\'ailleurs, le cl-setup-audio permet bien de basculer de Pipewire à ALSA .\r\n\r\nA noter que cl-setup-audio vous indiquera toujours pipewire, mais c\'est bien pulseaudio qui sera en place !\r\n(article original: https://www.linuxtricks.fr/news/10-logiciels-libres/510-calculate-linux-revenir-a-pulseaudio/)', '2021-09-28', NULL, '0013');

-- --------------------------------------------------------

INSERT INTO `comment` (`id`, `content`, `created_at`, `user_serial`, `article_id`, `comment_status_id`) VALUES
(1, 'Super article !', '2021-11-05', 2, 13, 1),
(2, 'Très interressant, merci...', '2021-11-05', 4, 13, 2),
(3, 'youpi le beau commentaire', '2021-11-09', 6, 13, 2),
(4, 'un autre commentaire', '2021-11-09', 6, 13, 2),
(5, 'un dernier  pour la route', '2021-11-09', 6, 13, 2),
(6, 'Sujet intéressant, mais à approfondir d\'avantage...\r\nMais j’apprécie quand même l\'article... :)', '2021-11-09', 6, 11, 2),
(7, 'Surprenant !', '2021-11-09', 6, 12, 1),
(8, 'Merci pour vos commentaires !', '2021-11-19', 1, 13, 1),
(9, 'Superbe ouvrage, je me suis procuré la cinquième édition d\'occasion, et j\'en suis ravi.\r\nUn très bon livre qui sort des sentiers battus en proposant une vision générique de la POO, au travers d\'exemples illustrés par différents langages.', '2021-11-24', 6, 4, 1);

-- --------------------------------------------------------

INSERT INTO `rating` (`id`, `user_serial`, `article_id`) VALUES
(1, 6, 13),
(26, 6, 12),
(49, 1, 12),
(54, 1, 13);

```