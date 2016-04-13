## browsing

```sql
CREATE TABLE IF NOT EXISTS browsing (
  id int(11) NOT NULL AUTO_INCREMENT,
  src_ip varchar(255) NOT NULL,
  dst_ip varchar(255) NOT NULL,
  src_port int(11) NOT NULL,
  dst_port int(11) NOT NULL,
  timestamp datetime NOT NULL,
  title text,
  url text,
  created_at datetime DEFAULT CURRENT_TIMESTAMP,
  browsing_time float,
  download int(11),
  PRIMARY KEY (id),
  KEY index_browsing_history_on_timestamp (timestamp),
  KEY index_browsing_history_on_src_ip (src_ip)
) ENGINE=InnoDB DEFAULT CHARSET=utf8
```

## door_meta

```sql
CREATE TABLE IF NOT EXISTS `door_meta` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `name` varchar(255) NOT NULL,
  `value` text,
  PRIMARY KEY (`id`),
  UNIQUE KEY `unique_negi_meta_on_name` (`name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

## word
```sql
CREATE TABLE IF NOT EXISTS word (
  id int(11) NOT NULL AUTO_INCREMENT,
  name varchar(255) NOT NULL,
  count int(11) DEFAULT 0,
  timestamp created_at DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  KEY index_word_on_created_at (created_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

## dpi
```sql

-- Created by DOOR to store dpi result
--
-- CREATE TABLE IF NOT EXISTS "dpi" (
--   id int(20) NOT NULL AUTO_INCREMENT,
--   src_ip varchar(255) NOT NULL,
--   dst_ip varchar(255) NOT NULL,
--   src_mac_addr varchar(255) NOT NULL,
--   dst_mac_addr varchar(255) NOT NULL,
--   src_port int(11) NOT NULL,
--   dst_port int(11) NOT NULL,
--   stream_id int(20) NOT NULL,
--   rule_id int(11) NOT NULL,
--   rule varchar(255) NOT NULL,
--   timestamp datetime NOT NULL
--   data text,
--   PRIMARY KEY (id)
-- ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

```