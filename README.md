import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

class Student
{
    private String name;
    private String rollNo;
    private String email;
    private String mobile;
    private String gender;
    private String course;

    Student(String name, String rollNo, String email,
            String mobile, String gender, String course)
    {
        this.name = name;
        this.rollNo = rollNo;
        this.email = email;
        this.mobile = mobile;
        this.gender = gender;
        this.course = course;
    }

    public String getDetails()
    {
        return "STUDENT REGISTRATION DETAILS\n\n"
                + "Name: " + name + "\n"
                + "Roll Number: " + rollNo + "\n"
                + "Email: " + email + "\n"
                + "Mobile: " + mobile + "\n"
                + "Gender: " + gender + "\n"
                + "Course: " + course;
    }
}

public class StudentRegistrationSystem extends JFrame
{
    JTextField nameField, rollField, emailField, mobileField;
    JComboBox<String> genderBox, courseBox;

    StudentRegistrationSystem()
    {
        setTitle("Student Registration System");
        setSize(450, 500);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);

        JPanel panel = new JPanel();
        panel.setLayout(null);
        panel.setBackground(Color.WHITE);

        JLabel title = new JLabel("STUDENT REGISTRATION");
        title.setBounds(100, 20, 280, 30);
        title.setFont(new Font("Arial", Font.BOLD, 20));
        panel.add(title);

        JLabel name = new JLabel("Student Name:");
        name.setBounds(40, 80, 120, 25);
        panel.add(name);

        nameField = new JTextField();
        nameField.setBounds(170, 80, 200, 25);
        panel.add(nameField);

        JLabel roll = new JLabel("Roll Number:");
        roll.setBounds(40, 125, 120, 25);
        panel.add(roll);

        rollField = new JTextField();
        rollField.setBounds(170, 125, 200, 25);
        panel.add(rollField);

        JLabel email = new JLabel("Email Address:");
        email.setBounds(40, 170, 120, 25);
        panel.add(email);

        emailField = new JTextField();
        emailField.setBounds(170, 170, 200, 25);
        panel.add(emailField);

        JLabel mobile = new JLabel("Mobile Number:");
        mobile.setBounds(40, 215, 120, 25);
        panel.add(mobile);

        mobileField = new JTextField();
        mobileField.setBounds(170, 215, 200, 25);
        panel.add(mobileField);

        JLabel gender = new JLabel("Gender:");
        gender.setBounds(40, 260, 120, 25);
        panel.add(gender);

        String genders[] = {"Select", "Male", "Female", "Other"};

        genderBox = new JComboBox<>(genders);
        genderBox.setBounds(170, 260, 200, 25);
        panel.add(genderBox);

        JLabel course = new JLabel("Course:");
        course.setBounds(40, 305, 120, 25);
        panel.add(course);

        String courses[] = {
            "Select", "Computer Engineering",
            "Information Technology", "Mechanical",
            "Civil", "Electrical"
        };

        courseBox = new JComboBox<>(courses);
        courseBox.setBounds(170, 305, 200, 25);
        panel.add(courseBox);

        JButton submit = new JButton("Submit");
        submit.setBounds(50, 370, 100, 35);
        panel.add(submit);

        JButton clear = new JButton("Clear");
        clear.setBounds(170, 370, 100, 35);
        panel.add(clear);

        JButton exit = new JButton("Exit");
        exit.setBounds(290, 370, 100, 35);
        panel.add(exit);

        submit.addActionListener(new ActionListener()
        {
            public void actionPerformed(ActionEvent e)
            {
                String n = nameField.getText().trim();
                String r = rollField.getText().trim();
                String em = emailField.getText().trim();
                String m = mobileField.getText().trim();

                String g = (String) genderBox.getSelectedItem();
                String c = (String) courseBox.getSelectedItem();

                if(n.isEmpty() || r.isEmpty() ||
                   em.isEmpty() || m.isEmpty() ||
                   g.equals("Select") || c.equals("Select"))
                {
                    JOptionPane.showMessageDialog(
                        null, "Please fill all the fields!");
                }
                else if(!em.matches("^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$"))
                {
                    JOptionPane.showMessageDialog(
                        null, "Enter a valid email address!");
                }
                else if(!m.matches("[0-9]{10}"))
                {
                    JOptionPane.showMessageDialog(
                        null, "Enter a valid 10-digit mobile number!");
                }
                else
                {
                    Student s = new Student(n, r, em, m, g, c);

                    JOptionPane.showMessageDialog(
                        null, s.getDetails(),
                        "Registration Successful",
                        JOptionPane.INFORMATION_MESSAGE);
                }
            }
        });

        clear.addActionListener(new ActionListener()
        {
            public void actionPerformed(ActionEvent e)
            {
                nameField.setText("");
                rollField.setText("");
                emailField.setText("");
                mobileField.setText("");
                genderBox.setSelectedIndex(0);
                courseBox.setSelectedIndex(0);
            }
        });

        exit.addActionListener(new ActionListener()
        {
            public void actionPerformed(ActionEvent e)
            {
                System.exit(0);
            }
        });

        add(panel);
        setVisible(true);
    }

    public static void main(String args[])
    {
        new StudentRegistrationSystem();
    }
}