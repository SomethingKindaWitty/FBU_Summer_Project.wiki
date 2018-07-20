The database functionality is based on a UserDatabase and a UserDao, both of which implement functionality allowed by Room.

The UserDatabase contains the [User Model](https://github.com/SomethingKindaWitty/FBU_Summer_Project/wiki/User-Model) entity, and an abstract instance of UserDao. It follows the [Singleton](https://www.geeksforgeeks.org/singleton-design-pattern/) design pattern in order to ensure only one instance of the database exists on a given device. 

The UserDao implements @Dao, and contains queries for accessing database information following SQLite formatting.


