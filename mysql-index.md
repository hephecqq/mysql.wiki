--创建全文索引
USE test;
CREATE TABLE city(city VARCHAR(100));
INSERT INTO city VALUES("fuzhou");
INSERT INTO city VALUES("guangzhou");
INSERT INTO city VALUES("chengdu");
INSERT INTO city VALUES("beijing");
INSERT INTO city VALUES("shanghai");
INSERT INTO city VALUES("chengdu");

SELECT * FROM city;

CREATE INDEX cityname ON city(city(3))

EXPLAIN SELECT * FROM city WHERE city='chengdu';

--使用profiling分析查询
SELECT @@profiling;
SELECT * FROM city;
SHOW profiles

SHOW profile FOR QUERY 51;

--删除索引
DROP INDEX cityname ON city;

CREATE TABLE city_memory(
	city_id SMALLINT UNSIGNED NOT NULL AUTO_INCREMENT,
	city VARCHAR(50) NOT NULL,
	country_id SMALLINT UNSIGNED NOT NULL,
	last_update TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
	PRIMARY KEY (city_id)
)ENGINE=MEMORY DEFAULT CHARSET=utf8

DESC city_memory;