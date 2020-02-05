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