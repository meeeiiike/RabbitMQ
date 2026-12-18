# RabbitMQ

## Questions

• What is the difference between two consumers sharing one queue and two subscriber queues bound to a fanout exchange?
When two queues bound to fanout exchange, all queues receive message. When two consumers share a queue, messages are only processed once

<img width="623" height="887" alt="Screenshot 2026-12-17 221922" src="https://github.com/user-attachments/assets/2d3b9b82-9ff3-47c4-9583-e290e05825b2" />

• When Analytics was stopped, what happened to its Ready count and to Notification processing?
Ready count increased, notifications worked as normal

• What is the difference between order.* and order.#? Give an example that matches one but not the other.
order.* wildcard means to match with exactly 1 dot seperated word, but order.# means 0 or more words. order.created.online would work for the # wildcard, but not the * wildcard, as it contains more than 1 dot seperated word.

<img width="307" height="411" alt="Screenshot 2026-12-17 222348" src="https://github.com/user-attachments/assets/fa14eba9-5b5d-45c3-882e-9e6bce35b52d" />

• Why did the event_listener.py program work for different queues without new Python code?
inside event.listener we set QUEUE_NAME to read target queue name from cmd line

• What is a poison message, and why does dead lettering require a configured route?
A message that fails and likley requeued, leads to infinite loop. Dead lettering needs configured route so a message can be queued elsewhere without losing them.
