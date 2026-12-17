# RabbitMQ

## Questions

• What is the difference between two consumers sharing one queue and two subscriber queues bound to a fanout exchange?
When two queues bound to fanout exchange, all queues receive message. When two consumers share a queue, messages are only processed once
# qoooos screenshoot if below is bad when pooshed:()
![alt text](image-1.png)

• When Analytics was stopped, what happened to its Ready count and to Notification processing?
Ready count increased, notifications worked as normal

• What is the difference between order.* and order.#? Give an example that matches one but not the other.
order.* wildcard means to match with exactly 1 dot seperated word, but order.# means 0 or more words. order.created.online would work for the # wildcard, but not the * wildcard, as it contains more than 1 dot seperated word.
![alt text](image-2.png)

• Why did the event_listener.py program work for different queues without new Python code?
inside event.listener we set QUEUE_NAME to read target queue name from cmd line

• What is a poison message, and why does dead lettering require a configured route?
A message that fails and likley requeued, leads to infinite loop. Dead lettering needs configured route so a message can be queued elsewhere without losing them.
