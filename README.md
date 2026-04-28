# Notes W01

## Client-Server communication

### REST API
<img width="788" height="505" alt="image" src="https://github.com/user-attachments/assets/2b20894b-a42b-4147-813a-c078f35ff46a" />

```java
  @GetMapping("/employees/{id}")
  Employee one(@PathVariable Long id) {
    
    return repository.findById(id)
      .orElseThrow(() -> new EmployeeNotFoundException(id));
  }

  @PutMapping("/employees/{id}")
  Employee replaceEmployee(@RequestBody Employee newEmployee, @PathVariable Long id) {
    
    return repository.findById(id)
      .map(employee -> {
        employee.setName(newEmployee.getName());
        employee.setRole(newEmployee.getRole());
        return repository.save(employee);
      })
      .orElseGet(() -> {
        return repository.save(newEmployee);
      });
  }

  @DeleteMapping("/employees/{id}")
  void deleteEmployee(@PathVariable Long id) {
    repository.deleteById(id);
  }
```

---

### gRPC API
<img width="552" height="327" alt="image" src="https://github.com/user-attachments/assets/f0281f12-0838-4373-8662-870e10a32435" />

```proto
syntax = "proto3";

message Request {
  int64 id = 1;
  string firstname = 2;
  string lastname = 3;
}

message Response {
  string message = 1;
}

service RegisterService {
  rpc RegisterUser(Request) returns (Response) {}
}

```
### Three-tier Architecture
<img width="1387" height="1015" alt="image" src="https://github.com/user-attachments/assets/d5e41089-6e89-4a3f-beab-48e965177240" />

---

### Monolithic VS Microservices
<img width="989" height="538" alt="image" src="https://github.com/user-attachments/assets/ba0a05dc-030f-4017-b081-4f938a10de7a" />

### Two-phase Commit 2PC
<img width="720" height="642" alt="image" src="https://github.com/user-attachments/assets/b918cfe7-c3a7-4372-bbc5-be7b72ac1331" />

### Saga Pattern
<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/cf597a7d-9029-4453-8e6c-bcf20007dd51" />

