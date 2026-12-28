# FastShip AI Test Cases

```csv
TC,weight_kg,distance_km,member,expected_baht,technique
TC01,0.5,30,none,50,EP
TC02,3,120,VIP,127.5,EP
TC03,1.0,50,none,50,BVA
TC04,1.1,51,regular,142.5,BVA
TC05,5.0,200,VIP,127.5,BVA
TC06,5.1,201,none,300,BVA
TC07,10.0,500,regular,285,BVA
TC08,10.1,501,VIP,467.5,BVA
TC09,20.0,1,none,350,BVA
TC10,0.0,30,none,REJECTED,BVA
TC11,20.1,30,none,REJECTED,BVA
```
