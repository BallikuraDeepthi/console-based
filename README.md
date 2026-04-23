# console-based
console based web application using the oops concepts
package com.project.Atm;

public class User {

	private long id;
	private String name;
	private double amount;
	private String accountnumber;
	private int pin;
	public long getId() {
		return id;
	}
	public void setId(long id) {
		this.id = id;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public double getAmount() {
		return amount;
	}
	public void setAmount(double amount) {
		this.amount = amount;
	}
	public String getAccountnumber() {
		return accountnumber;
	}
	public void setAccountnumber(String accountnumber) {
		this.accountnumber = accountnumber;
	}
	public int getPin() {
		return pin;
	}
	public void setPin(int pin) {
		this.pin = pin;
	}
	public User(long id, String name, double amount, String accountnumber, int pin) {
		super();
		this.id = id;
		this.name = name;
		this.amount = amount;
		this.accountnumber = accountnumber;
		this.pin = pin;
	}
  ***********************************************************************************************************************
  package com.project.Atm;

import java.util.Scanner;

public class Test {

	public static void main(String[] args) {
		User deepu = new User(1, "deepu", 2000, "12345", 4321);
		SBIbank bank;
		 Scanner scn= new Scanner(System.in);
		boolean flag=true;
		System.out.println("enter the the accountnumber");
		String acnum = scn.nextLine();
		System.out.println("enter the the pin");
		int pin = scn.nextInt();
		if(acnum.equals(deepu.getAccountnumber()) && pin==deepu.getPin()) {
			bank=new SBIbank(deepu);
		while(flag) {
			System.out.println("----------------------------------------------");
			System.out.println("1.check balance \n2.withdrawamount \n3.deposite \n4.changepin\n5.enqiery\n6.Exit");
			int n = scn.nextInt();
			switch (n) {
			case 1: {
				
				bank.checkbalance();
				break;
				
			}
			case 2:{
				bank.withdrawamount();
				break;
			}
			case 3:{
				bank.deposite();
				break;
			}case 4:{
				bank.changepin();
				break;
			}
			case 5:{
				bank.enqiery();
				break;
			}
			case 6:{
				System.out.println("thank you wisting us !!!!");
				System.out.println(deepu.getName()+" okay byeeeee");
				return;
			}
			default:
				System.out.println("not a valid a number check once give the correct number ");
			}
			System.out.println("---------------------------------------------------------");
			
		}
	
		
	}else {
		System.out.println("not a valid details");
	}
	}
	
}
*******************************************************************************************************************
package com.project.Atm;

import java.util.Scanner;

public class SBIbank implements Bank{

	private User user;
	private Scanner scn=new Scanner(System.in);
	
	public SBIbank(User user)
	{
		this.user=user;
	}

	public void checkbalance() {
		
		System.out.println("you are balnce is : "+user.getAmount());
	}

	
	public void withdrawamount() {
		
		System.out.println("Enter your amount : ");
		double amount = scn.nextDouble();
		if(amount<=0) {
			System.out.println(amount+" : this amount is invalid :: Please enter valid amount");
		}
		else if(amount>user.getAmount()){
			System.out.println(amount+" : insufficent funds !!!!!!");
		}
		else {
			user.setAmount(user.getAmount()-amount);
			System.out.println(amount+" amount is withdrawn successfully !!!!!");
		}
	}

	********************************************************************************************
	public void deposite() {
		System.out.println("Enter your amount : ");
		double amount = scn.nextDouble();
		if(amount<=0) {
			System.out.println(amount+" : this amount is invalid :: Please enter valid amount");
		}
		
		else {
			user.setAmount(user.getAmount()+amount);
			System.out.println(amount+" amount is deposite successfully !!!!!");
		}
		
	}


	public void changepin() {
		
		System.out.println("Enter your Old Pin : ");
		int oldpin = scn.nextInt();
		if(oldpin==user.getPin()) {
			System.out.println("Enter your new Pin : ");
			int newpin = scn.nextInt();
			if(newpin==oldpin) {
				System.out.println("your new pin is not same as your old pin !!!");
			}
			else {
				user.setPin(newpin);
				System.out.println("your pin is updated successfully !!!");
			}
		}
	}



  *************************************************************************************************
	public void enqiery() {
		 System.out.println("***** Account Details *****");
	        System.out.println("Account Holder : " + user.getName());
	        System.out.println("Account Number : " + user.getAccountnumber());
	        System.out.println("Available Balance : " + user.getAmount());
	        System.out.println("****************************");
		
	}

}



package com.project.Atm;

public interface Bank {

	void checkbalance();
	void withdrawamount();
	void deposite();
	void changepin();
	void enqiery();
}


	
	
	
}

