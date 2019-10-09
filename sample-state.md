```javascript
{
  entities: {
    listings: {
      1: {
        id: 1,
        title: "Elite designer modern suite",
        price: 99,
        vacant: true,
        host_id
      },
      2: {
        id: 2,
        title: "Manhattan lux loft",
        price: 165,
        vacant: false
      },
      3: {
        id: 3,
        title: "Peaceful Portland retreat",
        price: 76,
        vacant: true
      }
    },
    users: {
      5: {
        id: 115,
        email: "markzuck@fb.com",
        name: "Mark Zuckerberg",
        saved_listings: [1, 2]       
      },
      10: {
        id: 2,
        email: "anne@23andme.com",
        name: "Anne Wojcicki",
        saved_listings: [3]
      }
    },
   hosts: {
      10: {
        id: 10,
        name: "Alexis Johnson",
        listings: [1]
      },
      11: {
        id: 11,
        name: "Joey Forbes",
        listings: [2]
      },
      12: {
        id: 12,
        name: "Summer Winter",
        listings: [3]
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password!"]
  },
  session: { currentUserId: 12 }
}
```