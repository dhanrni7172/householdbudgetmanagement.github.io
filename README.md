# householdbudgetmanagement.github.io

# Household Budget Management System — JavaFX frontend + supporting code

This single-file document contains a ready-to-run **JavaFX** frontend (multi-page), supportive services (placeholders for Plaid, Calendar, Notifications), a Maven `pom.xml`, a MySQL schema, CSS theme, and instructions to run. Use this for your final project submission and adapt tokens/keys in the placeholder classes before connecting to real APIs.

---

## Project structure (suggested)

```
household-budget/
├─ pom.xml
├─ README.md
├─ src/main/java/com/household/
│  ├─ MainApp.java
│  ├─ db/Database.java
│  ├─ model/Expense.java
│  ├─ model/Goal.java
│  ├─ dao/ExpenseDAO.java
│  ├─ service/PlaidService.java
│  ├─ service/CalendarService.java
│  ├─ service/NotificationService.java
│  ├─ service/GamificationService.java
│  └─ ui/DashboardView.java
│  └─ ui/ExpensesView.java
│  └─ ui/GoalsView.java
└─ src/main/resources/theme.css
```

---

## pom.xml (Maven)
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.household</groupId>
  <artifactId>household-budget</artifactId>
  <version>1.0-SNAPSHOT</version>
  <properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <java.version>11</java.version>
    <javafx.version>20</javafx.version>
  </properties>
  <dependencies>
    <!-- JavaFX modules -->
    <dependency>
      <groupId>org.openjfx</groupId>
      <artifactId>javafx-controls</artifactId>
      <version>${javafx.version}</version>
    </dependency>
    <dependency>
      <groupId>org.openjfx</groupId>
      <artifactId>javafx-graphics</artifactId>
      <version>${javafx.version}</version>
    </dependency>

    <!-- MySQL connector -->
    <dependency>
      <groupId>mysql</groupId>
      <artifactId>mysql-connector-java</artifactId>
      <version>8.0.33</version>
    </dependency>

    <!-- HTTP client (OkHttp) for API calls -->
    <dependency>
      <groupId>com.squareup.okhttp3</groupId>
      <artifactId>okhttp</artifactId>
      <version>4.10.0</version>
    </dependency>

    <!-- JSON parsing -->
    <dependency>
      <groupId>com.google.code.gson</groupId>
      <artifactId>gson</artifactId>
      <version>2.10.1</version>
    </dependency>

    <!-- JavaMail for email (optional) -->
    <dependency>
      <groupId>com.sun.mail</groupId>
      <artifactId>jakarta.mail</artifactId>
      <version>2.1.1</version>
    </dependency>

    <!-- JFreeChart optional (for graphs) - using JavaFX charts by default -->

  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-compiler-plugin</artifactId>
        <version>3.8.1</version>
        <configuration>
          <source>${java.version}</source>
          <target>${java.version}</target>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

---

## SQL schema (MySQL)
```sql
CREATE DATABASE household_db;
USE household_db;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL,
  email VARCHAR(255),
  password_hash VARCHAR(255),
  points INT DEFAULT 0
);

CREATE TABLE expenses (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  title VARCHAR(255),
  category VARCHAR(100),
  amount DECIMAL(10,2),
  date DATE,
  note TEXT,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE goals (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  title VARCHAR(255),
  target_amount DECIMAL(10,2),
  current_amount DECIMAL(10,2) DEFAULT 0,
  deadline DATE,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

---

## theme.css (customized colors & gamified look)
```css
.root {
    -fx-font-family: 'Segoe UI', Arial;
}

/* Primary brand colors */
.header {
  -fx-background-color: linear-gradient(#6EE7B7, #3AB795); /* mint -> teal */
  -fx-padding: 14 20 14 20;
}

.sidebar {
  -fx-background-color: #0f172a; /* dark slate */
  -fx-padding: 10;
}

.content {
  -fx-background-color: linear-gradient(#ffffff, #f7fbff);
  -fx-padding: 20;
}

.card {
  -fx-background-radius: 12;
  -fx-effect: dropshadow(two-pass-box, rgba(10, 10, 10, 0.08), 10, 0, 0, 4);
  -fx-padding: 12;
}

.button-primary {
  -fx-background-color: #06b6d4; /* cyan */
  -fx-text-fill: white;
  -fx-background-radius: 8;
  -fx-padding: 8 14 8 14;
}

.badge {
  -fx-background-color: linear-gradient(#ffd166, #ff9f1c); /* gold */
  -fx-padding: 6 10 6 10;
  -fx-background-radius: 20;
  -fx-text-fill: black;
}
```

---

## Java source files (key files)

### MainApp.java
```java
package com.household;

import com.household.ui.DashboardView;
import com.household.ui.ExpensesView;
import com.household.ui.GoalsView;
import javafx.application.Application;
import javafx.geometry.Insets;
import javafx.scene.Scene;
import javafx.scene.control.Button;
import javafx.scene.control.Label;
import javafx.scene.layout.BorderPane;
import javafx.scene.layout.HBox;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

public class MainApp extends Application {

    private BorderPane root;
    private DashboardView dashboardView;
    private ExpensesView expensesView;
    private GoalsView goalsView;

    @Override
    public void start(Stage stage) {
        root = new BorderPane();
        root.getStyleClass().add("root");

        // Top header
        HBox header = new HBox();
        header.getStyleClass().add("header");
        header.setPadding(new Insets(10));
        Label title = new Label("Household Budget Manager");
        title.setStyle("-fx-font-size: 18px; -fx-text-fill: white;");
        header.getChildren().add(title);
        root.setTop(header);

        // Sidebar with navigation
        VBox sidebar = new VBox(10);
        sidebar.getStyleClass().add("sidebar");
        sidebar.setPadding(new Insets(12));
        Button btnDash = new Button("Dashboard");
        Button btnExpenses = new Button("Expenses");
        Button btnGoals = new Button("Goals");
        btnDash.getStyleClass().add("button-primary");
        btnExpenses.getStyleClass().add("button-primary");
        btnGoals.getStyleClass().add("button-primary");
        sidebar.getChildren().addAll(btnDash, btnExpenses, btnGoals);
        root.setLeft(sidebar);

        // Views
        dashboardView = new DashboardView();
        expensesView = new ExpensesView();
        goalsView = new GoalsView();

        root.setCenter(dashboardView.getView());

        // Button actions
        btnDash.setOnAction(e -> root.setCenter(dashboardView.getView()));
        btnExpenses.setOnAction(e -> root.setCenter(expensesView.getView()));
        btnGoals.setOnAction(e -> root.setCenter(goalsView.getView()));

        Scene scene = new Scene(root, 1100, 700);
        scene.getStylesheets().add(getClass().getResource("/theme.css").toExternalForm());

        stage.setTitle("Household Budget Manager");
        stage.setScene(scene);
        stage.show();
    }

    public static void main(String[] args) {
        launch();
    }
}
```

---

### ui/DashboardView.java
```java
package com.household.ui;

import javafx.geometry.Insets;
import javafx.scene.Node;
import javafx.scene.chart.PieChart;
import javafx.scene.chart.CategoryAxis;
import javafx.scene.chart.NumberAxis;
import javafx.scene.chart.BarChart;
import javafx.scene.chart.XYChart;
import javafx.scene.control.Label;
import javafx.scene.layout.HBox;
import javafx.scene.layout.VBox;

public class DashboardView {

    private VBox root;

    public DashboardView() {
        root = new VBox(12);
        root.getStyleClass().add("content");
        root.setPadding(new Insets(20));

        Label header = new Label("Dashboard");
        header.setStyle("-fx-font-size:20px; -fx-font-weight: bold;");

        // Pie chart for expense categories
        PieChart pie = new PieChart();
        pie.getData().add(new PieChart.Data("Rent", 40));
        pie.getData().add(new PieChart.Data("Groceries", 25));
        pie.getData().add(new PieChart.Data("Transport", 15));
        pie.getData().add(new PieChart.Data("Entertainment", 10));
        pie.getData().add(new PieChart.Data("Other", 10));

        // Bar chart for monthly spending (sample)
        CategoryAxis xAxis = new CategoryAxis();
        NumberAxis yAxis = new NumberAxis();
        BarChart<String, Number> bar = new BarChart<>(xAxis, yAxis);
        xAxis.setLabel("Month");
        yAxis.setLabel("Amount");
        XYChart.Series<String, Number> series = new XYChart.Series<>();
        series.setName("2025");
        series.getData().add(new XYChart.Data<>("Jan", 1200));
        series.getData().add(new XYChart.Data<>("Feb", 900));
        series.getData().add(new XYChart.Data<>("Mar", 1300));
        bar.getData().add(series);

        // Gamification badge area
        HBox badges = new HBox(10);
        Label badgeLabel = new Label("Badges: ");
        badgeLabel.setStyle("-fx-font-weight:bold; -fx-font-size:14px;");
        Label bronze = new Label("Saver: 100 pts"); bronze.getStyleClass().add("badge");
        Label streak = new Label("7-day Streak"); streak.getStyleClass().add("badge");
        badges.getChildren().addAll(badgeLabel, bronze, streak);

        root.getChildren().addAll(header, pie, bar, badges);
    }

    public Node getView() { return root; }
}
```

---

### ui/ExpensesView.java
```java
package com.household.ui;

import com.household.dao.ExpenseDAO;
import com.household.model.Expense;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.geometry.Insets;
import javafx.scene.Node;
import javafx.scene.control.*;
import javafx.scene.layout.HBox;
import javafx.scene.layout.VBox;

public class ExpensesView {

    private VBox root;
    private TableView<Expense> table;

    public ExpensesView() {
        root = new VBox(10);
        root.getStyleClass().add("content");
        root.setPadding(new Insets(16));

        Label header = new Label("Expenses");
        header.setStyle("-fx-font-size:18px; -fx-font-weight:bold;");

        table = new TableView<>();
        TableColumn<Expense, String> titleCol = new TableColumn<>("Title");
        titleCol.setCellValueFactory(c -> c.getValue().titleProperty());
        TableColumn<Expense, String> catCol = new TableColumn<>("Category");
        catCol.setCellValueFactory(c -> c.getValue().categoryProperty());
        TableColumn<Expense, Number> amtCol = new TableColumn<>("Amount");
        amtCol.setCellValueFactory(c -> c.getValue().amountProperty());

        table.getColumns().addAll(titleCol, catCol, amtCol);

        // Sample data - in real app use ExpenseDAO
        ObservableList<Expense> data = FXCollections.observableArrayList(
                new Expense(1, "Rent", "Housing", 800.00, null, "Monthly rent"),
                new Expense(1, "Grocery",
                        "Groceries", 120.50, null, "Weekly groceries")
        );
        table.setItems(data);

        // Add new expense form
        TextField txtTitle = new TextField(); txtTitle.setPromptText("Title");
        TextField txtCat = new TextField(); txtCat.setPromptText("Category");
        TextField txtAmt = new TextField(); txtAmt.setPromptText("Amount");
        Button btnAdd = new Button("Add Expense"); btnAdd.getStyleClass().add("button-primary");
        HBox form = new HBox(8, txtTitle, txtCat, txtAmt, btnAdd);

        btnAdd.setOnAction(e -> {
            // Basic validation and add to table (placeholder for DB insert)
            String t = txtTitle.getText();
            String c = txtCat.getText();
            double a = Double.parseDouble(txtAmt.getText());
            Expense ex = new Expense(1, t, c, a, null, "");
            table.getItems().add(ex);

            // TODO: call ExpenseDAO.insert(ex);
        });

        root.getChildren().addAll(header, table, form);
    }

    public Node getView() { return root; }
}
```

---

### ui/GoalsView.java
```java
package com.household.ui;

import com.household.model.Goal;
import javafx.geometry.Insets;
import javafx.scene.Node;
import javafx.scene.control.Label;
import javafx.scene.control.ProgressBar;
import javafx.scene.layout.VBox;

public class GoalsView {
    private VBox root;

    public GoalsView() {
        root = new VBox(12);
        root.getStyleClass().add("content");
        root.setPadding(new Insets(16));

        Label header = new Label("Savings Goals");
        header.setStyle("-fx-font-size:18px; -fx-font-weight:bold;");

        // Example goal
        Goal vacation = new Goal(1, 1, "Vacation", 2000.00, 600.00, null);
        Label g1 = new Label(vacation.getTitle() + " - $" + vacation.getCurrentAmount() + "/$" + vacation.getTargetAmount());
        ProgressBar p1 = new ProgressBar(vacation.getCurrentAmount() / vacation.getTargetAmount());

        root.getChildren().addAll(header, g1, p1);
    }

    public Node getView() { return root; }
}
```

---

### model/Expense.java
```java
package com.household.model;

import javafx.beans.property.*;
import java.time.LocalDate;

public class Expense {
    private IntegerProperty userId = new SimpleIntegerProperty();
    private IntegerProperty id = new SimpleIntegerProperty();
    private StringProperty title = new SimpleStringProperty();
    private StringProperty category = new SimpleStringProperty();
    private DoubleProperty amount = new SimpleDoubleProperty();
    private Object date; // for brevity
    private String note;

    public Expense(int userId, String title, String category, double amount, LocalDate date, String note) {
        this.userId.set(userId);
        this.title.set(title);
        this.category.set(category);
        this.amount.set(amount);
        this.note = note;
    }

    // getters for TableView binding
    public StringProperty titleProperty() { return title; }
    public StringProperty categoryProperty() { return category; }
    public DoubleProperty amountProperty() { return amount; }

    // other getters/setters omitted
}
```

---

### model/Goal.java
```java
package com.household.model;

public class Goal {
    private int id; private int userId; private String title; private double targetAmount; private double currentAmount; private java.time.LocalDate deadline;

    public Goal(int id,int userId, String title, double targetAmount, double currentAmount, java.time.LocalDate deadline) {
        this.id = id; this.userId = userId; this.title = title; this.targetAmount = targetAmount; this.currentAmount = currentAmount; this.deadline = deadline;
    }

    public String getTitle() { return title; }
    public double getTargetAmount() { return targetAmount; }
    public double getCurrentAmount() { return currentAmount; }
}
```

---

### db/Database.java
```java
package com.household.db;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class Database {
    private static final String URL = "jdbc:mysql://localhost:3306/household_db?useSSL=false";
    private static final String USER = "root"; // change
    private static final String PASS = "password"; // change

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }
}
```

---

### dao/ExpenseDAO.java (simplified)
```java
package com.household.dao;

import com.household.db.Database;
import com.household.model.Expense;

import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class ExpenseDAO {
    public static void insert(Expense e) throws SQLException {
        String sql = "INSERT INTO expenses (user_id, title, category, amount, date, note) VALUES (?,?,?,?,?,?)";
        try (Connection c = Database.getConnection(); PreparedStatement p = c.prepareStatement(sql)) {
            p.setInt(1, 1);
            p.setString(2, e.titleProperty().get());
            p.setString(3, e.categoryProperty().get());
            p.setDouble(4, e.amountProperty().get());
            p.setDate(5, java.sql.Date.valueOf(java.time.LocalDate.now()));
            p.setString(6, "");
            p.executeUpdate();
        }
    }

    public static List<Expense> listAll(int userId) throws SQLException {
        String sql = "SELECT * FROM expenses WHERE user_id = ?";
        List<Expense> out = new ArrayList<>();
        try (Connection c = Database.getConnection(); PreparedStatement p = c.prepareStatement(sql)) {
            p.setInt(1, userId);
            ResultSet rs = p.executeQuery();
            while (rs.next()) {
                Expense e = new Expense(userId, rs.getString("title"), rs.getString("category"), rs.getDouble("amount"), rs.getDate("date").toLocalDate(), rs.getString("note"));
                out.add(e);
            }
        }
        return out;
    }
}
```

---

## API Integration placeholders (safely structured)

### service/PlaidService.java (placeholder & mock)
```java
package com.household.service;

// NOTE: Plaid requires server-side secret keys. NEVER embed real keys in desktop apps.
// This class demonstrates structure; implement a secure server endpoint for Plaid token exchange.

public class PlaidService {

    // Example: start link token flow on server, open Plaid Link in webview, exchange public_token for access_token on server

    public static void connectPlaid() {
        // TODO: open WebView to your server endpoint that serves Plaid Link
        System.out.println("[PlaidService] This is a placeholder. Implement server-side Plaid integration and call from app.");
    }

}
```


### service/CalendarService.java (outline for Google/Outlook sync)
```java
package com.household.service;

// For Google Calendar -> use OAuth2 on a server or desktop flow. For Outlook -> Microsoft Graph.
// This placeholder shows where calendar sync calls would be placed.

public class CalendarService {
    public static void syncGoogleCalendar() {
        System.out.println("[CalendarService] Placeholder: implement Google OAuth2 and events insert via Calendar API.");
    }

    public static void syncOutlookCalendar() {
        System.out.println("[CalendarService] Placeholder: implement Microsoft Graph event creation.");
    }
}
```


### service/NotificationService.java (email & SMS outline)
```java
package com.household.service;

import javax.mail.*;
import javax.mail.internet.InternetAddress;
import javax.mail.internet.MimeMessage;
import java.util.Properties;

public class NotificationService {

    public static void sendEmail(String to, String subject, String body) {
        System.out.println("[Notification] sendEmail placeholder: configure SMTP settings and call this method.");
        // Example: use Jakarta Mail (JavaMail) with SMTP provider
    }

    public static void sendSMS(String phoneNumber, String message) {
        System.out.println("[Notification] sendSMS placeholder: integrate Twilio or other SMS provider securely on server-side.");
    }
}
```

---

### service/GamificationService.java
```java
package com.household.service;

public class GamificationService {
    public static int calculatePointsForExpense(double amount) {
        // example: small reward for logging expenses
        if (amount <= 0) return 0;
        int pts = (int) Math.max(1, Math.min(20, Math.round(10 - Math.log10(amount + 1))));
        System.out.println("[Gamification] Awarded points: " + pts);
        return pts;
    }

    public static String badgeForPoints(int points) {
        if (points >= 1000) return "Platinum Saver";
        if (points >= 500) return "Gold Saver";
        if (points >= 200) return "Silver Saver";
        return "Bronze";
    }
}
```

---

## README.md (run instructions)
```
# Household Budget Manager (JavaFX)

## Requirements
- Java 11+
- Maven
- MySQL (create `household_db` and run the SQL schema)

## How to run
1. Edit `db/Database.java` and set your DB credentials.
2. Build: `mvn clean package`
3. Run: `mvn javafx:run` or run MainApp from your IDE

## Notes on APIs
- Plaid: Use server-side webhooks and token exchange. Do NOT include secret keys in client.
- Google Calendar / Microsoft Graph: Use OAuth2 flow; register app in GCP / Azure.
- SMS / Email: Use Twilio (server) or SMTP provider securely.

## Final submission
Include your `src/` folder, `pom.xml`, and SQL schema file. Provide a short video demo showing UI flows.
```

---

## What I created for you
- 3-page JavaFX frontend (Dashboard, Expenses, Goals)
- Theme CSS with custom colors / gamified badges
- MySQL schema
- DAO pattern sample, services placeholders for Plaid, Calendar, Notifications
- Gamification helper
- Maven `pom.xml` and run instructions

---


