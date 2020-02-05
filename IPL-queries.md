**1.  Fetch Team Label**

_`db.IPLcollection.aggregate([`_
    _`{$group:{_id:null,"Labels": {$addToSet:"$label"}} },`_
    _`{$project:{"Team Labels":"$Labels",_id:0} }`_

_`])`_

**2 Players name Teamwise**

_`db.IPLcollection.aggregate([`_
    _`{$unwind:"$players" },`_
    _`{$project:{"players name":"$players.player","Player Role":"$players.role","Player Team":"$label","Player Price":"$players.price",_id:0}}`_
_`])`_



**3. Team Details**

> db.IPLcollection.find({},{"label":1,"team":1,"city":1,"coach":1,"home":1})

`{ "_id" : ObjectId("5e37a5ca8244c63e60f34aff"), "city" : "Mumbai, Maharashtra", "coach" : "Mahela Jaywardene", "home" : "Wankhede Stadium, Mumbai", "team" : "Mumbai Indians", "label" : "MI" }`
`{ "_id" : ObjectId("5e37a5ca8244c63e60f34b00"), "city" : "Delhi, NCR", "coach" : "Ricky Ponting", "home" : "Feroz Shah Kotla Ground", "team" : "Delhi Capitals", "label" : "DC" }`
`{ "_id" : ObjectId("5e37a5ca8244c63e60f34b01"), "city" : "Mohali, Punjab", "coach" : "Anil Kumble", "home" : "IS Bindra Stadium", "team" : "Kings XI Punjab", "label" : "KXIP" }`
`{ "_id" : ObjectId("5e37a5ca8244c63e60f34b02"), "city" : "Kolkata, West Bengal", "coach" : "Brendon McCullum", "home" : "Eden Gardens", "team" : "Kolkata Knight Riders", "label" : "KKR" }`
`{ "_id" : ObjectId("5e37a5ca8244c63e60f34b03"), "city" : "Jaipur, Rajasthan", "coach" : "Andrew McDonald", "home" : "Sawai Mansingh Stadium", "team" : "Rajasthan Royals", "label" : "RR" }`
`{ "_id" : ObjectId("5e37a5ca8244c63e60f34b04"), "city" : "Bengaluru, Karnataka", "coach" : "Simon Katich", "home" : "M. Chinnaswamy Stadium", "team" : "Royal Challengers Bangalore", "label" : "RCB" }`
`{ "_id" : ObjectId("5e37a5ca8244c63e60f34b05"), "city" : "Hyderabad, Telengana", "coach" : "Trevor Bayliss", "home" : "Rajiv Gandhi International Cricket Stadium", "team" : "Sunrisers Hyderabad", "label" : "SRH" }`
`{ "_id" : ObjectId("5e37a5ca8244c63e60f34b06"), "city" : "Chennai, Tamil Nadu", "coach" : "Stephen Fleming", "home" : "M.A. Chidambaram Stadium, Chennai", "team" : "Chennai Super Kings", "label" : "CSK" }`