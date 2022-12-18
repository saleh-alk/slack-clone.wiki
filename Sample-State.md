{ 
entities: {

  direct_messages: {
     1: { body: Hi how are you
          sender_id: 1
          receiver_id: 3
        },

     2: { body: How's the weather
          sender_id: 4
          receiver_id: 2
         },
                   }

   users:{
      1: { username: kevindurant
          id: 2
         },
      2: { username: neymar7
            id:4
         }
         }
    channels:{
              name: nba-topics
              admin_id: 6
              public: true
              description: nba stuff
             }
     
      },
  ui: {
    loading: true/false,
    modal: true/false
       },
   errors: {
           login: ["Incorrect username/password combination"],
           messagesForm: ["messages cannot be blank"],
           channelForm: ["messages cannot be blank"]
             },
  session: { currentUserId: 25 }  
}


}