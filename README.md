print("hello world")
age=25
print(type(age))
cgpa=9.5
print(type(cgpa))
#lets see an intresting topic in python that is type conversion 
pincode="560037"
print(type(pincode))
pincode=int(pincode)
print(type(pincode))
pincode=str(pincode)
print(type(pincode))
T=300
t=300.5
T=None
T=bool(T)
print(type(T))
#now lets see splitting of strings after spliting string will be stored in list format 
l="zareentaj"
L=l.split()
print(L)
print(type(L))
#or we can convert directly l=list(l)
f=[1,2,3,1,2,3,3,3,8]
print(set(f))    #temporary one 
print(f)
F=set(f)
print(F)   #permanenly stores in another variable
