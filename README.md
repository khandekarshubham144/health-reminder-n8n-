#  Workflow Design
Webhook → Function Node → Wait Node → Edit Fields Node -> MongoDB Node → Telegram Node

# Nodes Used
1-> Webhook Node
2-> Function Node
3-> Wait Node
4-> Edit field Node 
5-> MongoDB Node
6-> Telegram Node

 # Sample Request
  POST /set-reminder
  body-->   {
  "tasks": [
    { "task": "Drink water", "delay_minutes": 30 },
    { "task": "Walk", "delay_minutes": 60 }
  ]
}

# Sample Response 
  Health Reminder
Task: Drink water
This is not medical advice
