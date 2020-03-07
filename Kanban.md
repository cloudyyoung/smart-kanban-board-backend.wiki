## Fetch current user's kanban boards
`GET` **[/kanban/](https://kanban.proj.meonc.studio/api/kanban/)**
### Return value
`200` **OK**
```
{
   "id": 1,
   "type": "Kanban",
   "boards":[                                        // array of all boards
      {
         "id":"1",                                  // board id
         "title":"study",                           // board name
         "note":"",
         "columns":[                                 // column array of board "study"
            {
               "id":"1",                            // column id
               "title":"prepare",                   // column name
               "note":"",
               "events":[                            // event array of column "prepare" of board "study"
                  {
                     "id":"1",                      // event id
                     "title":"computer science",    // event name
                     "note":""
                  }
               ]
            },
            {
               "id":"2",                            // column id
               "title":"doing",                     // column name
               "note":"",
               "events":[]                           // event array of column "doing" of board "study"
            },
            {
               "id":"3",                            // column id
               "title":"done",                      // column name
               "note":"",
               "events":[]                           // event array of column "done" of board "study"
            }
         ]
      }
   ]
}
```