## Installation
Simple, the plugin is in the marketplace so just drag and press "next". 

## Usage
Ran this code
```java

public class User {
	String name;
	String pass;
	int age;
	
	
	User(String pass) {
		this.name="Stam";
		if(pass==null)
			throw new RuntimeErrorException(null);
		age=pass.length();
	}
	
	String getUserName() {
		return name;
	}
	
	int getAge() {
		return age;
		
	}
	
}

public class Check {
	public static void main(String[] args) {
		User s=new User("danny");
		assertEquals(s.getUserName(), "danny");
		assertEquals((new User(null)).getUserName(), "cloom");
		OptionalInt a;
		if (s.getAge()>2) 
			a=OptionalInt.empty();
		else
			a=OptionalInt.of(s.getAge());
		System.out.println(a.getAsInt());
		
	}
}


```

Seems helpful in case of exceptions you're no familiar with

## Bugs detected
In issue #185 no info about RunTimeException