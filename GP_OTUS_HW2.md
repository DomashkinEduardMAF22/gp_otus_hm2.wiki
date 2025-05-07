
1.Распоковал файлы в локальной папке

2.Выполнил команду передачи файлов на виртуальную машину

`C:\Windows\system32>scp -r C:\Users\devod\for_copy/* gpadmin@192.168.1.70:/home/gpadmin/datasets`


2.1 Зашел из командной строки в гп

C:\Users\devod>ssh gpadmin@192.168.1.71

3.Выполнил команду sudo и gpfdist

`[gpadmin@localhost datasets]$ sudo sed -i 's/.$//' lineitem.tbl`

`[gpadmin@localhost datasets]$ sudo sed -i 's/.$//' customer.tbl`

`[gpadmin@localhost datasets]$ sudo sed -i 's/.$//' nation.tbl`

`[gpadmin@localhost datasets]$ sudo sed -i 's/.$//' orders.tbl`

`[gpadmin@localhost datasets]$ sudo sed -i 's/.$//' partsupp.tbl`

`[gpadmin@localhost datasets]$ sudo sed -i 's/.$//' part.tbl`

`[gpadmin@localhost datasets]$ sudo sed -i 's/.$//' region.tbl`

`[gpadmin@localhost datasets]$ sudo sed -i 's/.$//' supplier.tbl`

`[gpadmin@localhost datasets]$ cd`

`[gpadmin@localhost ~]$ gpfdist -p 5555 -d/home/gpadmin/datasets/ &`


4.Дал доступ к файлам
`[gpadmin@localhost datasets]$ sudo chmod 777 -R ./`

5.Загрузил через external table и gpfdist

![image](https://github.com/user-attachments/assets/43596692-7f2f-4214-b6c0-3e657862e6c7)

6.Провел джоин и фильтрации на таблицах с партициями и без
-- Без партиций Execution time: 113.370 ms
-- С партициями Execution time: 19.224 ms


[sql в гринплам вставка д
[sql в гринплам запросы.txt](https://github.com/user-attachments/files/20040465/sql.txt)
анных.txt](https://github.com/user-attachments/files/20040460/sql.txt)
