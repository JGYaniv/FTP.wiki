```
{
  entities: {
    },
    users: {
      1: {
        id: 1,
        email: ‘malcolmxx99@gmail.com’,
        Phone: 2015429999,
        Admin: true, 
      },
      2: {
        id: 2,
        email: ‘janedoe@gmail.com’,
        Phone: 2126667777,
        Admin: false
      }
    },
    contacts: {
      Total: 99, 
    },
    Presets: {
      1: {
      Id: 1, 
      body: “medical attention needed”, 
      Admin_id: 1,
      Include_location?: ‘true’, 
      }
     
     2: {
	Id: 2, 
     	Body: “Reminder: the march will be tomorrow at 11 am EST”, 
 	Admin_id: 1, 
 	Include_location?: ‘false’, 
      }
Contact_types: {
     1: {
     Name: “general”,
},
    2: {
     Name: “medic”, 
},
Messages: {
  1: {
   Author_id: 1, 
   Timestamp: “2020-07-05 11:23:54”,   
   Body: “march starting in 2 hours.”,
  },
 2: {
   Author_id: 2, 
   Timestamp: “2020-06-19 05:45:32”,
   Body: “medical attention needed on 96th and Broadway.”,
 }
},
    },
	
  ui: {
    loading: true/false
    New_contact_form: {
      Phone: 2015756427,
      Contact_type: ‘general’, 
},
    New_preset_form: { 
     Message: “Medical Attention Needed”, 
     Contact_type: “Medic”,
},
  },
    New_user_form: {
     Username: “yahniv54”, 
     Email: ‘jyahniv54@gmail.com’, 
     phone: ‘6467892456’, 
     Contact_type: ‘general’, 
}
  errors: {
    login: ["Incorrect username/password combination"],
    Signup: [“Invalid email”],
  },

  session: { currentUserId: 2 }
}
```