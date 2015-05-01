
# Versioning

It is critical for this system to be able to understand the evolution of a count. To that effect the database is insert only. 

The "version" column contains an ascending numerical identifier where the current version is always 0. The next previous version is 1, and so on.

Every insert also updates all previous versions by version+1. This is best done in a trigger, such that the DAO doesn't need to worry about it and just simply pushes an insert into the table.

In the future, there will be a "time-line browser" which allows someone to browse through time and see how the count evolved, on the screen. This is future functionality. 

