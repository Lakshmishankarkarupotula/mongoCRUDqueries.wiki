**1.  Fetch Team Label**

>db.IPLcollection.aggregate([

    {$group:{_id:null,"Labels": {$addToSet:"$label"}} },
    {$project:{"Team Labels":"$Labels",_id:0} }

])

**2 Players name Teamwise**

>db.IPLcollection.aggregate([

    {$unwind:"$players" },
    {$project:{"Name":"$players.player","Role":"$players.role","Team":"$label","Price":"$players.price",_id:0}}
    
])


**3. Team Details**

>db.IPLcollection.aggregate([
    
    {$project:{"Team Labels":"$label","Home":"$home","Coach":"$coach",_id:0} }

])

**4. Role Count Teamwise**

>db.IPLcollection.aggregate([

    {$unwind:"$players"},
    {$group:{_id:{"Label":"$label","players":"$players.role"},"Count":{"$sum":1}}},
    {$project:{"Team":"$_id.Label","Role":"$_id.players","Count":"$Count",_id:0}},
    {$sort:{"Team":1}}
])

**5. Role Statistics Teamwise**

>db.IPLcollection.aggregate([

    {$unwind:"$players"},
    {$group:{_id:{"Label":"$label","players":"$players.role"},"Count":{"$sum":1},"Price":{"$sum":"$players.price"} }},
    {$project:{"Team":"$_id.Label","Role":"$_id.players","Count":"$Count","Price":"$Price",_id:0}},
    {$sort:{"Team":1}}
])

**6. Sort Player by Salary**

>db.IPLcollection.aggregate([

    {$unwind:"$players"},
    {$group:{_id:{"Player":"$players.player","Label":"$label","Role":"$players.role","Price":"$players.price"}}},
    {$project:{"Player":"$_id.Player","Team":"$_id.Label","Role":"$_id.Role","Price":"$_id.Price",_id:0}},
    {$sort:{"Price":-1}}
])

7. Maximum Paid Player By Role
 
>db.IPLcollection.aggregate([

    {$unwind:"$players"},
    {$match:{"players.role":"Wicket Keeper"}},
    {$group:{_id:{"Label":"$label","Role":"$players.role","Name":"$players.player","Price":"$players.price"},"Count":{"$sum":1} }},
    {$project:{"Name":"$_id.Name","Team":"$_id.Label","Role":"$_id.Role","Price":"$_id.Price",_id:0}},
    {$sort:{"Price":-1}}
])

8. Player Name Role Wise for a selected Team

>db.IPLcollection.aggregate([

    {$unwind:"$players"},
    {$group:{_id:{"Label":"$label","Role":"$players.role","Name":"$players.player","Price":"$players.price"},"Count":{"$sum":1} }},
    {$project:{"Name":"$_id.Name","Team":"$_id.Label","Role":"$_id.Role","Price":"$_id.Price",_id:0}},
    {$sort:{"Team":1,"Role":1}}
])

**9. Total Spending Teamwise**

>db.IPLcollection.aggregate([
        
        {$unwind:"$players"},
        {$group:{_id:"$label","total": {$sum:"$players.price"}} },
        {$project:{"Label":"$Label","total":1}}
        
])
