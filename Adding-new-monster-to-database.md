## In MySQL:

`ALTER TABLE database.table`

`ADD COLUMN MonsterName int AFTER NextMonsterName;`

`UPDATE database.table`

`SET MonsterName = 0 WHERE isnull(MonsterName);`


## In code:

### cogs/databasecog.py

add to table definition:    
`Column('MonsterName', Integer, default=0)`

