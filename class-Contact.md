public class Contact implements Comparable<Contact> {

private String name, emailAddress, address, birthday, notes;

private int phoneNumber;
	    
public Contact(String name, String emailAddress, String address, String birthday, String notes, int phoneNumber) {

this.name = name;

this.emailAddress = emailAddress;

this.address = address;

this.birthday = birthday;

this.notes = notes;

this.phoneNumber = phoneNumber;

}
	    
public String getName() {
return name;
}



public void setName(String name) {
this.name = name;
}



public String getEmailAddress() {
return emailAddress;
}



public void setEmailAddress(String emailAddress) {
this.emailAddress = emailAddress;
}



public String getAddress() {
return address;
}



public void setAddress(String address) {
this.address = address;
}



public String getBirthday() {
return birthday;
}



public void setBirthday(String birthday) {
this.birthday = birthday;
}



public String getNotes() {
return notes;
}



public void setNotes(String notes) {
this.notes = notes;
}



public int getPhoneNumber() {
return phoneNumber;
}



public void setPhoneNumber(int phoneNumber) {
this.phoneNumber = phoneNumber;
}



@Override
public int compareTo(Contact obj) {
// TODO Auto-generated method stub
return this.name.compareTo(obj.name);
}

}



