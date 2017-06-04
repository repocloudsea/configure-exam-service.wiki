# Customizing Spring Data MongoDB #

As we all know Spring Data is an aid to writing repository style data access layer. No doubt Spring Data helps in eliminating boiler plate code by providing some of the basic CRUD functionality for the entity. But how about leveraging this feature along with providing ```` business specific custom implementation ```` of query methods. Well, the authors of Spring Data have designed it such that it supports this usecase.

However you need to familiarize to the  nomenclature Spring data understands to interpret the implementation as intended. ````This Blog aims at helping you get started with custom implementation of query or even reuse library implementation by providing appropriate inputs````. So lets get started.......

## Writing Custom Query method in Spring Data MongoDB ##

Let's assume we have a usecase which is not satisfied by spring Data and we intend to provide an implementation to fulfill the business scenario. Consider ````Person```` is a MongoDB collection, consisting of an embedded object ````Address```` and we are trying to write a custom query to fetch Person having a certain age  and living in a given locality.


```java
package com.test.model;

import org.springframework.data.mongodb.core.mapping.Document;
import org.springframework.data.annotation.Id;

@Document
public class Person{

    @Id
    private String id;

    private String firstname;

    private String lastname;

    private String emailId;

    private int age;

    private Address address;

    //getters and setters for the above attributes
}

public class Address{

  private String streetNum;

  private String locality;

  private String state;

  private String country;

  private int pincode;

  //getters and setters for the above attributes
}

```
Write a custom repository interface with the query method signature

```java
package com.test.repository;

import com.test.model.Person;

public interface PersonRepositoryCustom
{
  public List<Person> fetchPersonByAgeAndLocality(int age, String locality);
}
```
Provide the implementation of the custom query method in an class having "Impl" as the postfix in the class name as its the default postfix  
> Note: In case of annotation driven java configuration Repository infrastructure tries to autodetect custom implementations by scanning for classes below the package where core repository interface (PersonRepository) is present.

```java
package com.test.repository;

import com.test.model.Person;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.mongodb.core.MongoOperations;
import org.springframework.data.mongodb.core.query.Criteria;
import org.springframework.data.mongodb.core.query.Query;

public class PersonRepositoryImpl implements PersonRepositoryCustom
{
  private final MongoOperations operations;

	  @Autowired
	  public PersonRepositoryImpl(MongoOperations operations) {

	    this.operations = operations;
	  }

    @Override
    	public List<Person> fetchPersonByAgeAndLocality(int age, String locality) {
    		Query searchQuery = new Query();
                searchQuery.addCriteria(Criteria.where("age").is(age));
                searchQuery.addCriteria(Criteria.where("address.locality").is(locality));
    		List<Person> people = operations.find(searchQuery, Person.class);
    		return people;
    	}
}
```

It possible to have a custom repository class having postfix other than "Impl".In such case these classes need to follow the naming convention of appending the namespace element’s attribute **repository-impl-postfix**  to the found repository interface name.

Example:Configuration example
```xml
<repositories base-package="com.test.repository" />

<repositories base-package="com.test.repository" repository-impl-postfix="Implementation" />

```
The first configuration example will try to look up a class com.test.repository.PersonRepositoryImpl to act as custom repository implementation, whereas the second example will try to lookup com.test.repository.PersonRepositoryImplementation.

Finally, make sure that the core repository interface extends the custom repository interface. By injecting **PersonRepository** , you can invoke both spring data library and custom implementation.

```java
package com.test.repository;


import com.test.model.Person;
import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

@RepositoryRestResource
public interface PersonRepository extends MongoRepository<String,Person> , PersonRepositoryCustom {

}

```
