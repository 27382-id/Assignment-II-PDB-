# 🗄 Oracle Pluggable Database (PDB) Project

## 📌 Project Overview
This project demonstrates the creation, verification, and deletion of a Pluggable Database (PDB) in Oracle Multitenant Architecture and also how to configure OEM.

The objective is to:
-Create a pluggable database
- Create a temporary PDB
- Verify that the PDB exists
- Create a user inside the PDB
- Delete the PDB completely
- Confirm that it has been removed

## 🏗 Oracle Architecture Concept

Oracle Multitenant Architecture includes:

- CDB (Container Database)
- CDB$ROOT (Root Container)
- PDB$SEED (Template database)
- User-created PDBs

In this project, a temporary PDB is created using the naming convention:

ar_to_delete_pdb_27382

![Uploading PDB creation.png…]()


## 🛠 Tools Used

- Oracle Database 19c
- SQL*Plus or SQL Developer
- Windows OS

## ⚙ Steps Performed

### 1️⃣ Connect to CDB as SYSDBA

```sql
CONNECT sys/password AS SYSDBA;
