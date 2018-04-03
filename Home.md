CREATE TABLE `point` (
	`u_id` INT(11) NOT NULL,
	`a_num` INT(11) NOT NULL,
	`cardnum` BIGINT(20) NOT NULL,
	`a_date` DATE NULL DEFAULT NULL,
	`a_time` DATETIME NULL DEFAULT NULL,
	`mem_store_num` INT(11) NOT NULL,
	`division` INT(11) NOT NULL,
	`point` INT(11) NOT NULL,
	PRIMARY KEY (`a_num`)
)
COLLATE='latin1_swedish_ci'
ENGINE=InnoDB
;


CREATE TABLE `user` (
	`u_id` INT(11) NOT NULL AUTO_INCREMENT,
	`id` VARCHAR(50) NOT NULL,
	`name` VARCHAR(50) NOT NULL,
	`phone` VARCHAR(50) NOT NULL,
	`regidate` DATE NOT NULL,
	`cardnum` BIGINT(50) NOT NULL,
	`point` INT(11) NOT NULL,
	PRIMARY KEY (`u_id`)
)
COLLATE='latin1_swedish_ci'
ENGINE=InnoDB
AUTO_INCREMENT=2000010
;

