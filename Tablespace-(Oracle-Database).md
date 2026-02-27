* **Tablespace:**
***
All datafiles are associated with a tablespace. One tablespace can have multiple datafiles. Tablespace represents logical storage, and datafiles represent physical storage in the database.

<img width="464" height="472" alt="image" src="https://github.com/user-attachments/assets/1aa72a16-212b-4b30-896f-ed1021b7b7e1" />

**Creating table space: We create tablespaces to store specific user or application data separately. Datafiles can be placed in different locations for better security and recovery purposes.**
***
Creating one table space name “roy” with the datafile name “roy01.dbf” size is 100M, Now its get reflecting below.
<img width="724" height="366" alt="image" src="https://github.com/user-attachments/assets/d12bc46c-f660-42c7-8b4d-469a6b6dc082" />

If file size is full 100M then user not able to logged in and database also not work, for avoiding that kind of situation, we have to give max size and how it will get extended let see. For that another datafile need to create or whatever we creating first time that time we can mention all those, under same tablespace name, just giving max 300M, after 150M full getting 50M extend, again 50M like this way it will store up to 300M.

<img width="724" height="139" alt="image" src="https://github.com/user-attachments/assets/e3b20e4d-2183-4b54-bc2b-a48f15ef30da" />

<img width="722" height="410" alt="image" src="https://github.com/user-attachments/assets/c4c68595-4e28-4c86-bbe0-769b9c6b1bbf" />

If we want to drop any datafile from tablespace, we can’t delete first datafile of any tablespace, from second onwards we can delete, here ‘roy’ table space have two data file roy01 and roy02, roy01 can’t delete

***
<img width="845" height="420" alt="image" src="https://github.com/user-attachments/assets/38b27151-04d8-4825-97c8-78bc5bffe00b" />

Which table space we can’t drop:

<img width="722" height="375" alt="image" src="https://github.com/user-attachments/assets/2bfcf432-bf93-41ab-a5ca-a6486b91f052" />

<img width="718" height="171" alt="image" src="https://github.com/user-attachments/assets/30209e7c-a820-4260-8057-2ca413b18452" />

Whatever tablespace we create manually for specific user or application that we can drop also we can offline that rest we can’t do anything.

There are three type of table spaces are there.

***
1. Normal tablespace.
2. Undo tablespace.
3. Temp tablespace.

Handling undo files:

***
Here my default undo tablespace name is ‘UNDOTBS1’ and data file ‘undotbs01.dbf’ want to change that default, now create one undo tablespace along with data file.

<img width="726" height="191" alt="image" src="https://github.com/user-attachments/assets/43e02700-4fc7-4849-832f-2a831329b7fc" />

After creating the undo tablespace manually we have to set that, than it become automatic undo file, from where get rollback or any update, delete, insert run prior data get stored in undo file.

<img width="721" height="194" alt="image" src="https://github.com/user-attachments/assets/7e9916db-2d3d-418e-9a48-029e9f2764d5" />

<img width="727" height="92" alt="image" src="https://github.com/user-attachments/assets/6f829c15-b484-4e9c-82df-7fbecefafce7" />

<img width="727" height="194" alt="image" src="https://github.com/user-attachments/assets/4555422d-cb11-4415-bce6-e7b5d209bf8c" />

Here we drop undo tablespace, prior there was undotbs1 after creating undotbs2, I set the undo table space “undotbs2” become active, try to drop that through the error but “undotbs1” easily get drop, when there was only one not able to drop “undotbs1”.

<img width="720" height="161" alt="image" src="https://github.com/user-attachments/assets/9f559c85-2612-4b76-86b9-b8780697a90c" />
