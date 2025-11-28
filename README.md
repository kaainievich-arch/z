public class StudentInfo {
    private String studentName;
    private int studentAge;
    private static final String SCHOOL_NAME = "IT College";

    public StudentInfo(String name, int age) {
        studentName = name;
        studentAge = age;
    }

    public void printInfo() {
        System.out.println("Name: " +  studentName);
        System.out.println("Age: " +  studentAge);
        System.out.println("School: " +  SCHOOL_NAME);
    }

    public static void main(String[] args) {
        StudentInfo s = new StudentInfo("Akram", 18);
        s.printInfo();
    }
}
