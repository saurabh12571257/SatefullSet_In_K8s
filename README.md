## What is a StatefulSet?

A StatefulSet in Kubernetes is used to manage stateful applications such as databases.
It provides:

- Stable pod identity
- Persistent storage
- Ordered pod deployment and scaling

---------------------------

Expected pods:

app-0
app-1
app-2
---------------------------
Client
   │
Headless Service
   │
StatefulSet
   │
Pods (app-0, app-1, app-2)
   │
Persistent Volumes
