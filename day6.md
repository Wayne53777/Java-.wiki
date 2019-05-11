package cn.zzzwz.day6;

public class AbstractDemo02 {

	/**
	 * 抽象类的特点
	 * 1.抽象方法只能放在抽象类中
	 * 2.抽象类和抽象方法都是被abstract修饰的
	 * 3.抽象类不能被创建对象（不能实例化）
	 * 4.抽象类中可以有非抽象方法的
	 * 5.抽象类和类是继承关系
	 * 6.如果一个类继承了抽象类，要么就重写所有的方法，要么就他本身设置为抽象类
	 * @author Administrator
	 *
	 *员工需求
	 *程序员：姓名，年龄，工号，工资，工作
	 *项目经理：姓名，年龄，工号，工资，奖金，工作
	 *
	 *
	 */

	public static void main(String[] args) {
		
	}

	 public  class Yuangong {
		 String name;
		 int age;
		 int num;
		 int  money;
		 int job;
		 public void printinfo("姓名："+name+",年龄："+age+",工资:"+) {
	 }

package cn.zzzwz.day6;

public class Student {
	String name;
	private int age;

public  void printStuInfo(){
	System.out.println("------------");
	System.out.println("姓名"+name);
	System.out.println("年龄"+age);
}


public int  getAge() {
	return age;
}
public void setAge(int age) {
	this.age=age;
	
}
public void setName(String name) {
	this.name=name;
	class baskerball 
	
	
	w 
	
}}

package cn.zzzwz.day6;

public class StudentTest {
		public static void main(String[] args) {	
			Student stu1=new Student();
			stu1.name="优秀";
			//stu1.age=25;
			stu1.getAge();
			stu1.printStuInfo();
			stu1.setAge(15);
			stu1.printStuInfo();
			stu1.setName("赵敏");
			stu1.printStuInfo();
		}
	}

