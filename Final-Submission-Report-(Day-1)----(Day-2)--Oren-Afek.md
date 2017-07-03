# Final Submission Report

## Day I
## Installation:
The User Guide is very clear. Very nice screenshots.
I've downloaded a new version of **Eclipse (Oxygen)** and it worked perfectly using the first method of installation (Using the Eclipse Marketplace).
To sum up, installation was smooth, very clear and very quickly!

![Instal](https://user-images.githubusercontent.com/15859817/27769066-28ed8466-5f2a-11e7-929d-0eea16de7fe8.png)

## User Guide
The first steps went down easily. 
According to the guide, The plugin shuold help me with exceptions, so i've written a crushy code:
``` java
public class Tambalooloo {
	
	public static class TambaloolooException extends Exception {
			
	}

	static class X {
		void f() {
			System.out.println("X::f");
		}
	}
	
	static class Y extends X {
		@Override
		public void f() { 
			System.out.println("Y::f");
		}
	}
	
	
	public static void main(String[] args) throws Exception {
		X[] arr = new X[2];
		arr[0] = new X();
		arr[1] = new Y();
		((Y)arr[0]).f();
	}

}
```
After running this code, I've selected Active project as written:
![Selecting project](https://user-images.githubusercontent.com/15859817/27769210-d8224e82-5f2d-11e7-96f9-d2d3c46564f9.png)

hitting : `Ctrl + 6` opened the **Bug Query** website:
![BugQueryWebSite](https://user-images.githubusercontent.com/15859817/27769257-c69b5522-5f2e-11e7-84e1-46ef168cedc5.png)
No answer was really right for me :(, but i guess this is because I've created my own exception.

After that, I went on testing with two exceptions being thrown from code (added the following snippet):
``` java
if(((char)System.in.read()) == 'c') {
    throw new TambaloolooException();
}
```
and got an error after applying the plugin: 
![Error](https://user-images.githubusercontent.com/15859817/27769367-ab31cd14-5f30-11e7-8159-f76ff8fbf0b9.PNG)

## Day II
This time, after reinspecting the code from yesterday, I got a clearer, better feedback:
![image](https://user-images.githubusercontent.com/15859817/27788386-0b9e8bd6-5ff1-11e7-8359-8c48217cd5de.png).

Now moving on to a standard java code (not my `Tambalooloo` one).
Expecting to get help with this classic OOPY Conformance - buggy code:
``` java
private static void addString(Object[] a) {
		if(a.length >= 2) {
			a[1] = "";
		}
	}
	public static void main(String[] args) throws Exception {
		Object[] o = new Integer[2];
		o[0] = 1;
		addString(o);
	}
```
This time I got an amaizng report, very helpful!!!!
![image](https://user-images.githubusercontent.com/15859817/27788855-dcf9a7a0-5ff2-11e7-8224-f2ddc1560a4b.png)
 