```javascript
{
  entities: {
    homes: {
      1: {
        id: 1,
        title: "Elite designer modern suite",
        price: 99,
        vacant: true,
        host_id: 5
      },
      2: {
        id: 2,
        title: "Manhattan lux loft",
        price: 165,
        vacant: false,
        host_id: 5
      },
      3: {
        id: 3,
        title: "Peaceful Portland retreat",
        price: 76,
        vacant: true,
        host_id: 2
      }
    },
    users: {
      5: {
        id: 115,
        email: "markzuck@fb.com",
        name: "Mark Zuckerberg",
        ownListingIds: [1, 2]       
      },
      10: {
        id: 2,
        email: "anne@23andme.com",
        name: "Anne Wojcicki",
        ownListingIds: [3]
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