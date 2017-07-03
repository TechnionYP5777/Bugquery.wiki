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
	public static void main(String[] args) throws FileNotFoundException {
		User s=new User("danny");
		assertEquals(s.getUserName(), "yossi");
		assertEquals((new User(null)).getUserName(), "cloom");
		OptionalInt a;
		if (s.getAge()>2) 
			a=OptionalInt.empty();
		else
			a=OptionalInt.of(s.getAge());
		System.out.println(a.getAsInt());
		
		List<Integer> g=new ArrayList<>();
		g.add(5);
		g.add(6);
		g.add(7);
		g.get(-1);
		g.get(8);
		
		File file = new File("file.txt");
		FileReader fr = new FileReader(file); 
		List<String> ls=null;
		ls.get(0);
	}
}


```

Seems helpful in case of exceptions you're no familiar with

## Bugs detected
In issue #185 no info about RunTimeException
<br/>
In issue #196, problem in TraceMarker