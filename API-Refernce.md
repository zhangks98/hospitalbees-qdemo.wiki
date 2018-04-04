# API

## Requests

### **GET** - /queues/tail

#### Description
Get the tail element of the current queue

#### CURL

```sh
curl -X GET "http://localhost:8080/queues/tail"
```

### **GET** - /queues

#### Description
Get a list of all the active queue numbers

#### CURL

```sh
curl -X GET "http://localhost:8080/queues"
```

### **GET** - /queues/0000

#### CURL

```sh
curl -X GET "http://localhost:8080/queues/0000"
```

#### Path Parameters

- **RequestVariable** should respect the following schema:

```
{
  "type": "string",
  "default": "0000"
}
```

### **DELETE** - /queues/reset

#### Description
Reset the clinic queue repository

#### CURL

```sh
curl -X DELETE "http://localhost:8080/queues/reset"
```

### **POST** - /checkin/00012018-04-03T15:300020/

#### Description
Check-in for online booking, if the queue is missed, this will automatically reactivate the booking

#### CURL

```sh
curl -X POST "http://localhost:8080/checkin/00012018-04-03T15:300020/"
```

#### Path Parameters

- **RequestVariable** should respect the following schema:

```
{
  "type": "string",
  "default": "00012018-04-03T15:300020"
}
```

### **POST** - /queues

#### Description
Create local queue number that is NOT booked online

#### CURL

```sh
curl -X POST "http://localhost:8080/queues"
```

### **PUT** - /queues/notify

#### Description
Notfiy the head of the queue

#### CURL

```sh
curl -X PUT "http://localhost:8080/queues/notify"
```

### **DELETE** - /queues/0001/complete

#### Description
Make the queue number complete and remove from the repository
Must notify first

#### CURL

```sh
curl -X DELETE "http://localhost:8080/queues/0001/complete"
```

#### Path Parameters

- **RequestVariable** should respect the following schema:

```
{
  "type": "string",
  "default": "0001"
}
```

### **PUT** - /queues/0000/miss

#### Description
Set the queue number as missed, must notify first

#### CURL

```sh
curl -X PUT "http://localhost:8080/queues/0000/miss"
```

#### Path Parameters

- **RequestVariable** should respect the following schema:

```
{
  "type": "string",
  "default": "0000"
}
```

### **PUT** - /queues/0000/reactivate

#### Description
Reactivate the specified queue number, must be a missed queue number

#### CURL

```sh
curl -X PUT "http://localhost:8080/queues/0000/reactivate"
```

#### Path Parameters

- **RequestVariable** should respect the following schema:

```
{
  "type": "string",
  "default": "0000"
}
```

## References

