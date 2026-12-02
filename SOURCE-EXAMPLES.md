# Source examples

The following compact examples are intended to be saved as individual Java files and compiled with the JDK. JavaFX examples need JavaFX libraries configured.

## 1. Event queue simulation (EventQueueSimulation.java)
```java
import java.util.ArrayDeque;
import java.util.Queue;
public class EventQueueSimulation {
  public static void main(String[] args) {
    Queue<String> events = new ArrayDeque<>();
    events.add("Door sensor: OPEN");
    events.add("Motion sensor: DETECTED");
    events.add("Temperature sensor: 29 C");
    System.out.println("Event loop started");
    while (!events.isEmpty()) {
      String event = events.remove();
      System.out.println("Dequeued: " + event);
      System.out.println("Handler responding to: " + event);
    }
    System.out.println("Event queue is empty");
  }
}
```

## 2. Procedural calculator (ProceduralCalculator.java)
```java
import java.util.Scanner;
public class ProceduralCalculator {
  public static void main(String[] args) {
    try (Scanner in = new Scanner(System.in)) {
      System.out.print("First number: "); double a = in.nextDouble();
      System.out.print("Operator (+ - * /): "); String op = in.next();
      System.out.print("Second number: "); double b = in.nextDouble();
      double result;
      switch (op) {
        case "+" -> result = a + b;
        case "-" -> result = a - b;
        case "*" -> result = a * b;
        case "/" -> { if (b == 0) { System.out.println("Cannot divide by zero"); return; } result = a / b; }
        default -> { System.out.println("Unsupported operator"); return; }
      }
      System.out.printf("Result: %.2f%n", result);
    } catch (java.util.InputMismatchException ex) {
      System.out.println("Please enter valid numbers.");
    }
  }
}
```

## 3. Observer pattern (ObserverDemo.java)
```java
import java.util.*;
public class ObserverDemo {
  interface Observer { void update(double value); }
  static class WeatherStation {
    private final List<Observer> observers = new ArrayList<>();
    void subscribe(Observer o) { observers.add(o); }
    void unsubscribe(Observer o) { observers.remove(o); }
    void setTemperature(double t) {
      for (Observer o : List.copyOf(observers)) o.update(t);
    }
  }
  public static void main(String[] args) {
    WeatherStation station = new WeatherStation();
    Observer phone = t -> System.out.println("Phone: " + t + " C");
    Observer dashboard = t -> System.out.println("Dashboard: " + t + " C");
    station.subscribe(phone); station.subscribe(dashboard);
    station.setTemperature(26.5); station.unsubscribe(phone);
    station.setTemperature(27.0);
  }
}
```

## 4. Swing event handler (SwingButtonDemo.java)
```java
import javax.swing.*;
public class SwingButtonDemo {
  public static void main(String[] args) {
    SwingUtilities.invokeLater(() -> {
      JFrame frame = new JFrame("Event Handler Demo");
      JButton button = new JButton("Click me");
      JLabel status = new JLabel("Waiting");
      button.addActionListener(e -> status.setText("Button event handled"));
      JPanel panel = new JPanel();
      panel.add(button); panel.add(status);
      frame.setContentPane(panel);
      frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
      frame.pack(); frame.setLocationRelativeTo(null); frame.setVisible(true);
    });
  }
}
```

## 5. JavaFX event handler (JavaFXEventDemo.java)
```java
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;
public class JavaFXEventDemo extends Application {
  public void start(Stage stage) {
    Label status = new Label("Waiting");
    Button button = new Button("Click");
    button.setOnAction(e -> status.setText("Event handled"));
    stage.setScene(new Scene(new VBox(12, status, button), 360, 180));
    stage.show();
  }
  public static void main(String[] args) { launch(args); }
}
```

## 6. Background task concept
Use JavaFX Task for lengthy work. Override call() for background processing, then use setOnSucceeded and setOnFailed to update the interface. Do not update JavaFX controls directly from the worker thread.
