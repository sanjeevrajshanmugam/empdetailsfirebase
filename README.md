
# Ex.No:1 To create a employee details fields and to display the employee details using Firebase Database in Android Studio.


## AIM:

To create and display the employee details using Firebase Database in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Artic Fox)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as HelloWorld and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display the employee details in MainActivity file.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the DatabaseTable using the firebasedatabase”.
Developed by: SANJEEV RAJ S
Registeration Number : 212223220096
*/
```

### MainActivity.java
```java
package com.example.employeefirebase;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import android.widget.Toast;

import androidx.annotation.NonNull;
import androidx.appcompat.app.AppCompatActivity;

import com.google.firebase.database.DataSnapshot;
import com.google.firebase.database.DatabaseError;
import com.google.firebase.database.DatabaseReference;
import com.google.firebase.database.FirebaseDatabase;
import com.google.firebase.database.ValueEventListener;

public class MainActivity extends AppCompatActivity {

    EditText edtId, edtName, edtSalary;
    Button btnCreate, btnUpdate, btnDelete;
    TextView txtEmployees;

    DatabaseReference database;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        edtId = findViewById(R.id.edtId);
        edtName = findViewById(R.id.edtName);
        edtSalary = findViewById(R.id.edtSalary);

        btnCreate = findViewById(R.id.btnCreate);
        btnUpdate = findViewById(R.id.btnUpdate);
        btnDelete = findViewById(R.id.btnDelete);

        txtEmployees = findViewById(R.id.txtEmployees);

        database = FirebaseDatabase.getInstance().getReference("employees");

        btnCreate.setOnClickListener(v -> createEmployee());

        btnUpdate.setOnClickListener(v -> updateEmployee());

        btnDelete.setOnClickListener(v -> deleteEmployee());

        displayEmployees();
    }

    // CREATE
    private void createEmployee() {

        String id = edtId.getText().toString();
        String name = edtName.getText().toString();
        String salary = edtSalary.getText().toString();

        if (id.isEmpty() || name.isEmpty() || salary.isEmpty()) {
            Toast.makeText(this, "Enter all details", Toast.LENGTH_SHORT).show();
            return;
        }

        Employee employee = new Employee(id, name, salary);

        database.child(id).setValue(employee)
                .addOnSuccessListener(unused -> {
                    Toast.makeText(this,
                            "Employee Created",
                            Toast.LENGTH_SHORT).show();

                    clearFields();
                })
                .addOnFailureListener(e ->
                        Toast.makeText(this,
                                "Error: " + e.getMessage(),
                                Toast.LENGTH_SHORT).show());
    }

    // UPDATE
    private void updateEmployee() {

        String id = edtId.getText().toString();
        String name = edtName.getText().toString();
        String salary = edtSalary.getText().toString();

        if (id.isEmpty() || name.isEmpty() || salary.isEmpty()) {
            Toast.makeText(this,
                    "Enter all details",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        Employee employee = new Employee(id, name, salary);

        database.child(id).setValue(employee)
                .addOnSuccessListener(unused -> {
                    Toast.makeText(this,
                            "Employee Updated",
                            Toast.LENGTH_SHORT).show();

                    clearFields();
                })
                .addOnFailureListener(e ->
                        Toast.makeText(this,
                                "Error: " + e.getMessage(),
                                Toast.LENGTH_SHORT).show());
    }

    // DELETE
    private void deleteEmployee() {

        String id = edtId.getText().toString();

        if (id.isEmpty()) {
            Toast.makeText(this,
                    "Enter Employee ID",
                    Toast.LENGTH_SHORT).show();
            return;
        }

        database.child(id).removeValue()
                .addOnSuccessListener(unused -> {
                    Toast.makeText(this,
                            "Employee Deleted",
                            Toast.LENGTH_SHORT).show();

                    clearFields();
                })
                .addOnFailureListener(e ->
                        Toast.makeText(this,
                                "Error: " + e.getMessage(),
                                Toast.LENGTH_SHORT).show());
    }

    // DISPLAY
    private void displayEmployees() {

        database.addValueEventListener(new ValueEventListener() {

            @Override
            public void onDataChange(@NonNull DataSnapshot snapshot) {

                StringBuilder data = new StringBuilder();

                for (DataSnapshot employeeSnapshot : snapshot.getChildren()) {

                    Employee employee =
                            employeeSnapshot.getValue(Employee.class);

                    if (employee != null) {

                        data.append("ID: ")
                                .append(employee.id)
                                .append("\n");

                        data.append("Name: ")
                                .append(employee.name)
                                .append("\n");

                        data.append("Salary: ")
                                .append(employee.salary)
                                .append("\n\n");
                    }
                }

                txtEmployees.setText(data.toString());
            }

            @Override
            public void onCancelled(@NonNull DatabaseError error) {

                Toast.makeText(MainActivity.this,
                        "Failed to load data",
                        Toast.LENGTH_SHORT).show();
            }
        });
    }

    private void clearFields() {

        edtId.setText("");
        edtName.setText("");
        edtSalary.setText("");
    }
}
```

### Employee.java
```java
package com.example.employeefirebase;

public class Employee {

    public String id;
    public String name;
    public String salary;

    public Employee() {
        // Required by Firebase
    }

    public Employee(String id, String name, String salary) {
        this.id = id;
        this.name = name;
        this.salary = salary;
    }
}
```
### activity_main.xml
```xml
<?xml version="1.0" encoding="utf-8"?>

<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="20dp">

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="EMPLOYEE DETAILS"
        android:textSize="24sp"
        android:textStyle="bold"
        android:gravity="center"
        android:layout_marginBottom="20dp"/>

    <EditText
        android:id="@+id/edtId"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Employee ID"
        android:inputType="text"/>

    <EditText
        android:id="@+id/edtName"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Employee Name"
        android:inputType="text"/>

    <EditText
        android:id="@+id/edtSalary"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:hint="Employee Salary"
        android:inputType="number"/>

    <Button
        android:id="@+id/btnCreate"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="CREATE"/>

    <Button
        android:id="@+id/btnUpdate"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="UPDATE"/>

    <Button
        android:id="@+id/btnDelete"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="DELETE"/>

    <TextView
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Employee Details"
        android:textSize="20sp"
        android:textStyle="bold"
        android:layout_marginTop="20dp"/>

    <ScrollView
        android:layout_width="match_parent"
        android:layout_height="0dp"
        android:layout_weight="1">

        <TextView
            android:id="@+id/txtEmployees"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="17sp"
            android:padding="10dp"/>

    </ScrollView>

</LinearLayout>
```

## OUTPUT

### Application
<img width="1376" height="768" alt="output 1" src="https://github.com/user-attachments/assets/b14b1257-fd0b-4555-9841-b515597a893f" />


### Firebase
<img width="1362" height="768" alt="Output 2" src="https://github.com/user-attachments/assets/df7348da-a215-4d83-a245-593461b94e37" />




## RESULT
Thus a Simple Android Application create a firebase database and to display the employee details using Firbase Real Time Database in Android Studio is developed and executed successfully.
