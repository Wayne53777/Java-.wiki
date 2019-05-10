 成员变量和局部变量
 1、定义位置：成员变量定义在类中，局部定义在方法中；
 2、作用域：成员变量作用域整个类
 	  局部变量只作用与定义它的方法或者语句中使用
 3、内存中：成员变量储存在堆中
           局部变量春储存在栈中，不会自动复制
 4、生命周期：成员变量在对象被回收的时候销毁；
 	     局部变量在方法或者语句执行的时候被创建，执行完销毁。
public class Test02 {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int x=5;
		{
			x = 6;
			int y =7;
		System.out.println(x);
		System.out.println(y);
	}
		System.out.println(x);   
		//System.out.println(y);
		}}
一个子类只能继承一个父类，但一个父类可以有多个子类，子类可以继承父类的成员变量及成员方法，同时也可以定义自己的成员变量和成员方法
public class Lol {
	String name;
	double version;
	String agent;
	public Lol (String name,double version,String agent) {
		this.name = name;
		this.version = version;
		this.agent = agent;
	}
public void start () {
	System.out.println("游戏启动。。。。");
}
public void pause() {
	System.out.println("游戏暂停。。。。");
}
public void exit() {
	System.out.println("游戏关闭。。。。");
}
}