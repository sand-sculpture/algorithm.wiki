### mysql锁种类
1.   Record Lock ：行锁
1.   Gap Lock：    间隙锁，锁定一个范围，但是不包括记录本身。
1.   Next-Key Lock ： 等于Record Lock + Gap Lock锁定一个范围并且锁定记录本身。
