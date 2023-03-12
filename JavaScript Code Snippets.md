## Create custom prototype in javascript 
```js  
const users = [{
    id: 1,
    name: 'Manjusha Kalla',
    phone: '02225429789'
},
{
    id: 2,
    name: 'Sai Prashad',
    phone: '07922748183'
}]  
      
function User() {
	this.users = [];
};
      
User.prototype.setUser = function(){
  	return this.users = users
};
  
User.prototype.getUser = function(id){
    let users = [...this.users]
    const filteredUsers = users.filter((item) => item.id === id);
	return filteredUsers
};

User.prototype.getUsers = function(){
    return this.users
};

User.prototype.addUser = function(data){
	let users = [...this.users]
    users.push(data)
	return this.users = users
}; 

User.prototype.removeUser = function(id){
	let users = [...this.users]
    const filteredUsers = users.filter((item) => item.id !== id);
	return this.users = filteredUsers
};
    
var authobj = new User();

authobj.setUser()
authobj.addUser({id: 3, name: 'Aalia Bhasin', phone: '02228092081'})
authobj.removeUser(1)
const updatedUsers = authobj.getUsers()
const userDetails = authobj.getUser(2)

console.log({updatedUsers, userDetails})
```


## Add custom method in Array.prototype in javascript

```js
const contacts = [
    {
        latter: 'M',
        name: 'Manjusha Kalla',
        phone: '02225429789'
    },
    {
        latter: 'S',
        name: 'Sai Prashad',
        phone: '07922748183'
    },
    {
        latter: 'A',
        name: 'Aalia Bhasin',
        phone: '02228092082'
    },
    {
        latter: 'T',
        name: 'Talika Dugal',
        phone: '02225386500'
    },
    {
        latter: 'M',
        name: 'Mukul Atwal',
        phone: '02227454631'
    },
    {
        latter: 'R',
        name: 'Rajni Pradhan',
        phone: '04027892419'
    },
    {
        latter: 'S',
        name: 'Sanjana Kakar',
        phone: '02224146428'
    },
    {
        latter: 'P',
        name: 'Priya Dhillon',
        phone: '02223841925'
    },
    {
        latter: 'A',
        name: 'Aparajita Edwin',
        phone: '02224092856'
    },
    {
        latter: 'L',
        name: 'Lata Khosla',
        phone: '02228321292'
    },
    {
        latter: 'L',
        name: 'Lata Khosla',
        phone: '02228321292'
    }
]

Array.prototype.groupBy = function(key) {
  let updatedItem = this.reduce((item, { ...rest }) => {
      item[rest[key]] = item[rest[key]] || { key: rest[key], items: [] };
      item[rest[key]]["items"].push(rest)
      return item;
  }, {})
  return Object.values(updatedItem)
}

const data = contacts.groupBy('latter')

console.log(data)

```