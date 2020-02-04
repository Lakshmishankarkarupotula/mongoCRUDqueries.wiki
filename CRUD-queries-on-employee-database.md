//this document consists of the crud queries for the employee database in mongodb

**1. Get the details of all the faculty.**
> db.faculty.find({})

`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abeb"), "name" : "Krish", "age" : 35, "gender" : "M", "exp" : 10, "subjects" : [ "DS", "C", "OS" ], "type" : "Full Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abec"), "name" : "Manoj", "age" : 38, "gender" : "M", "exp" : 12, "subjects" : [ "JAVA", "DBMS" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abed"), "name" : "Anush", "age" : 32, "gender" : "F", "exp" : 8, "subjects" : [ "C", "CPP" ], "type" : "Part Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abee"), "name" : "Suresh", "age" : 40, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abef"), "name" : "Rajesh", "age" : 35, "gender" : "M", "exp" : 7, "subjects" : [ "DS", "C", "OS" ], "type" : "Full Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf0"), "name" : "Mani", "age" : 38, "gender" : "F", "exp" : 10, "subjects" : [ "JAVA", "DBMS", "OS" ], "type" : "Part Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf1"), "name" : "Sivani", "age" : 32, "gender" : "F", "exp" : 8, "subjects" : [ "C", "CPP", "MATHS" ], "type" : "Part Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf2"), "name" : "Nagesh", "age" : 39, "gender" : "M", "exp" : 11, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf3"), "name" : "Nagesh", "age" : 35, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", ".Net", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf4"), "name" : "Latha", "age" : 40, "gender" : "F", "exp" : 13, "subjects" : [ "MATHS" ], "type" : "Full Time", "qualification" : "Ph.D" }`

**2. Get the count of all faculty members.**

> db.faculty.count()

`10`

**3. Get all the faculty members whose qualification is “Ph.D”.**

> db.faculty.find( { "qualification" : "Ph.D" })


`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abec"), "name" : "Manoj", "age" : 38, "gender" : "M", "exp" : 12, "subjects" : [ "JAVA", "DBMS" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abee"), "name" : "Suresh", "age" : 40, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf0"), "name" : "Mani", "age" : 38, "gender" : "F", "exp" : 10, "subjects" : [ "JAVA", "DBMS", "OS" ], "type" : "Part Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf2"), "name" : "Nagesh", "age" : 39, "gender" : "M", "exp" : 11, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf3"), "name" : "Nagesh", "age" : 35, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", ".Net", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf4"), "name" : "Latha", "age" : 40, "gender" : "F", "exp" : 13, "subjects" : [ "MATHS" ], "type" : "Full Time", "qualification" : "Ph.D" }`

> db.faculty.find( { "qualification" : "Ph.D" }).count()

`6`

**4. Get all the faculty members whose experience is between 8 to 12 years.**

> db.faculty.find( { "exp":{ $gt : 8 , $lt : 12} })

`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abeb"), "name" : "Krish", "age" : 35, "gender" : "M", "exp" : 10, "subjects" : [ "DS", "C", "OS" ], "type" : "Full Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abee"), "name" : "Suresh", "age" : 40, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf0"), "name" : "Mani", "age" : 38, "gender" : "F", "exp" : 10, "subjects" : [ "JAVA", "DBMS", "OS" ], "type" : "Part Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf2"), "name" : "Nagesh", "age" : 39, "gender" : "M", "exp" : 11, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf3"), "name" : "Nagesh", "age" : 35, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", ".Net", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`

> db.faculty.find( { "exp":{ $gt : 8 , $lt : 12} }).count()
`5`

**5. Get all the faculty members who teach “MATHS” or “NETWORKING”.**

> db.faculty.find( { $or: [{"subjects": "MATHS" },{"subjects" : "NETWORKING"} ] })

`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abee"), "name" : "Suresh", "age" : 40, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf1"), "name" : "Sivani", "age" : 32, "gender" : "F", "exp" : 8, "subjects" : [ "C", "CPP", "MATHS" ], "type" : "Part Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf2"), "name" : "Nagesh", "age" : 39, "gender" : "M", "exp" : 11, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf3"), "name" : "Nagesh", "age" : 35, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", ".Net", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf4"), "name" : "Latha", "age" : 40, "gender" : "F", "exp" : 13, "subjects" : [ "MATHS" ], "type" : "Full Time", "qualification" : "Ph.D" }`

> db.faculty.find( { $or: [{"subjects": "MATHS" },{"subjects" : "NETWORKING"} ] }).count()

`5`

**6. Get all the faculty members who teach “MATHS” and whose age is more than 30 years and qualification must be “Ph.D”.**

> db.faculty.find( { $and: [{"subjects": "MATHS" },{"age" : { $gt: 30} }, {"qualification" : "Ph.D"} ] }).pretty()

`{`
        `"_id" : ObjectId("5e38f46df6c4ddfc32c5abf4"),`
        `"name" : "Latha",`
        `"age" : 40,`
        `"gender" : "F",`
        `"exp" : 13,`
        `"subjects" : [`
                `"MATHS"`
        `],`
        `"type" : "Full Time",`
        `"qualification" : "Ph.D"`
`}`

>  db.faculty.find( { $and: [{"subjects": "MATHS" },{"age" : { $gt: 30} }, {"qualification" : "Ph.D"} ] }).pretty().count()

`1`

**7. Get all the faculty members who are working part-time or who teach “JAVA”.**
> db.faculty.find( { $or: [{"subjects": "JAVA" },{"type" : "Part Time"} ] })

`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abec"), "name" : "Manoj", "age" : 38, "gender" : "M", "exp" : 12, "subjects" : [ "JAVA", "DBMS" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abed"), "name" : "Anush", "age" : 32, "gender" : "F", "exp" : 8, "subjects" : [ "C", "CPP" ], "type" : "Part Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abee"), "name" : "Suresh", "age" : 40, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf0"), "name" : "Mani", "age" : 38, "gender" : "F", "exp" : 10, "subjects" : [ "JAVA", "DBMS", "OS" ], "type" : "Part Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf1"), "name" : "Sivani", "age" : 32, "gender" : "F", "exp" : 8, "subjects" : [ "C", "CPP", "MATHS" ], "type" : "Part Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf2"), "name" : "Nagesh", "age" : 39, "gender" : "M", "exp" : 11, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf3"), "name" : "Nagesh", "age" : 35, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", ".Net", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`

> db.faculty.find( { $or: [{"subjects": "JAVA" },{"type" : "Part Time"} ] }).count()

`7`

**8. Add the following new faculty members:**

`{ "name":"Suresh Babu", "age":55,"gender":"M","exp":25,subjects:["MATHS","DE"],"type":"Full Time", "qualification":"Ph.D"}`

> db.faculty.insertOne({ "name":"Suresh Babu", "age":55,"gender":"M","exp":25,subjects:["MATHS","DE"],"type":"Full Time", "qualification":"Ph.D"})

`{`
        `"acknowledged" : true,`
        `"insertedId" : ObjectId("5e39b8a5f6c4ddfc32c5abf5")`
`}`

> db.faculty.find()

`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abeb"), "name" : "Krish", "age" : 35, "gender" : "M", "exp" : 10, "subjects" : [ "DS", "C", "OS" ], "type" : "Full Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abec"), "name" : "Manoj", "age" : 38, "gender" : "M", "exp" : 12, "subjects" : [ "JAVA", "DBMS" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abed"), "name" : "Anush", "age" : 32, "gender" : "F", "exp" : 8, "subjects" : [ "C", "CPP" ], "type" : "Part Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abee"), "name" : "Suresh", "age" : 40, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abef"), "name" : "Rajesh", "age" : 35, "gender" : "M", "exp" : 7, "subjects" : [ "DS", "C", "OS" ], "type" : "Full Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf0"), "name" : "Mani", "age" : 38, "gender" : "F", "exp" : 10, "subjects" : [ "JAVA", "DBMS", "OS" ], "type" : "Part Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf1"), "name" : "Sivani", "age" : 32, "gender" : "F", "exp" : 8, "subjects" : [ "C", "CPP", "MATHS" ], "type" : "Part Time", "qualification" : "M.Tech" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf2"), "name" : "Nagesh", "age" : 39, "gender" : "M", "exp" : 11, "subjects" : [ "JAVA", "DBMS", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf3"), "name" : "Nagesh", "age" : 35, "gender" : "M", "exp" : 9, "subjects" : [ "JAVA", ".Net", "NETWORKING" ], "type" : "Full Time", "qualification" : "Ph.D" }`
`{ "_id" : ObjectId("5e38f46df6c4ddfc32c5abf4"), "name" : "Latha", "age" : 40, "gender" : "F", "exp" : 13, "subjects" : [ "MATHS" ], "type" : "Full Time", "qualification" : "Ph.D" }`
**`{ "_id" : ObjectId("5e39b8a5f6c4ddfc32c5abf5"), "name" : "Suresh Babu", "age" : 55, "gender" : "M", "exp" : 25, "subjects" : [ "MATHS", "DE" ], "type" : "Full Time", "qualification" : "Ph.D" }`**

> db.faculty.find().count()

`11`


**9. Update the data of all faculty members by increment their age and exp by one year.**

**10. Update the faculty “Sivani” with the following data: update qualification to “Ph.D” and type to “Full Time”.**

**11. Update all faculty members who are teaching “MATHS” such that they should now also teach “PSK”.**

**12. Delete all faculty members whose age is more than 55 years.**

**13. Get only the name and qualification of all faculty members.**

**14. Get the name, qualification and exp of all faculty members and display the same in ascending order of exp.**

**15. Sort the faculty details by their age (descending order) and get the details of the first five faculty members only.**