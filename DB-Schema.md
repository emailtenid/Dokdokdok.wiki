##Dokdokdok DB Schema

CREATE SCHEMA dok

CREATE TABLE `dok`.`member` (
  `id` INT NOT NULL,
  `password` VARCHAR(45) NOT NULL,
  PRIMARY KEY (`id`))

CREATE TABLE `dok`.`book` (
  `book_no` INT NOT NULL,
  `book_name` VARCHAR(45) NOT NULL,
  `explain` TINYTEXT NOT NULL,
  PRIMARY KEY (`book_no`))

CREATE TABLE `dok`.`apply` (
  `apply_no` INT NOT NULL,
  `id` INT NOT NULL,
  `book_name` VARCHAR(45) NOT NULL,
  `apply_text` LONGTEXT NOT NULL,
  PRIMARY KEY (`apply_no`))

CREATE TABLE IF NOT EXISTS `dok`.`review` (
  `id` INT NOT NULL,
  `book_no` INT NOT NULL,
  `review_text` LONGTEXT NOT NULL,
  PRIMARY KEY (`id`))
