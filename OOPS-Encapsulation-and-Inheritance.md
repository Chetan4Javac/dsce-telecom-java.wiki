## Encapsulation

Every piece of code written in OOPS paradigm is inside a class. Ideally, variables should be declared with **private access** and public methods called **getters** and **setters** are defined to read and write data respectively.

For Ex:

		public class Student {
			private String firstName;
			private String lastName;
		
			public String getFirstName() {
				return firstName;
			}
		
			public void setFirstName(String firstName) {
				this.firstName = firstName;
			}
		
			public String getLastName() {
				return lastName;
			}
		
			public void setLastName(String lastName) {
				this.lastName = lastName;
			}
		
		}
In the above code firstName and lastName are instance variables and are declared with private access i.e they cannot be dirrectly accessed outside the class as below:

			Student student = new Student(); // Line 1
			student.firstName = "name"; // Line 2
In the above code Line 2 will cause compile time issue as firstName is declared as private.

Code should be updated as follows to read or get firstName value from student instance using getter public method:

			student.getFirstName()

Code should be updated as follows to write or set firstName value from student instance using setter public method:

			student.setFirstName("name");

**Note**: A class such as Student class defined above which stores only data and does not have any business logic is know as a **Java Bean** or **POJO(Plain Old Java Object)**. 
## Inheritance

In OOPS paradigm inheritance addresses **generalization** and **specialization** of classes along with **code re usability**:

Consider classes as below:

**Person** class with member attributes **firstName**, **lastName** and **address**

**Student** class with member attributes firstName, lastName and address, **usn**, **courseName**

**Employee** class with member attributes firstName, lastName and address, **employeeID**, **salary**

In the above scenario,
Person can be made a generic or super class to Student and Employee specialized or sub classes. Inheritance makes it possible.

By making Student and Employee as sub classes of Person class they inherit attributes firstName, lastName and address from super class. One has to just declare other specific attributes such as usn and courseName in case of Student and employeeId, salary in case of Employee class.

For source code on inheritance please checkout source code from repository using SVN client.