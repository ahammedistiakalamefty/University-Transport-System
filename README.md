import java.util.*;



interface Payment {
    void pay(double amount);
    String getPaymentInfo();
}

interface Reportable {
    void generateReport(List<TransportRecord> records);
}



class BkashPayment implements Payment {
    private String transactionId;

    @Override
    public void pay(double amount) {
        this.transactionId = "BK" + System.currentTimeMillis();
        System.out.println("bKash payment successful. Amount: " + amount + ", Txn ID: " + transactionId);
    }

    @Override
    public String getPaymentInfo() {
        return "bKash, Txn ID: " + transactionId;
    }
}

class CardPayment implements Payment {
    private String last4Digits;

    public CardPayment(String last4Digits) {
        this.last4Digits = last4Digits;
    }

    @Override
    public void pay(double amount) {
        System.out.println("Card payment successful. Amount: " + amount + ", Card ****" + last4Digits);
    }

    @Override
    public String getPaymentInfo() {
        return "Card ****" + last4Digits;
    }
}

class CashPayment implements Payment {
    @Override
    public void pay(double amount) {
        System.out.println("Cash received. Amount: " + amount);
    }

    @Override
    public String getPaymentInfo() {
        return "Cash Payment";
    }
}



abstract class Person {
    private String name;
    private String id;

    public Person(String name, String id) {
        this.name = name;
        this.id  = id;
    }


    public String getName() { return name; }
    public String getId()   { return id;   }

    public void setName(String name) { this.name = name; }
    public void setId(String id)     { this.id = id;     }
}

abstract class Student extends Person {
    private String department;
    private String pickupLocation;
    private String dropLocation;
    private String busName;

    public Student(String name, String id, String department,
                   String pickupLocation, String dropLocation, String busName) {
        super(name, id);
        this.department = department;
        this.pickupLocation = pickupLocation;
        this.dropLocation = dropLocation;
        this.busName = busName;
    }

    public String getDepartment() { return department; }
    public String getPickupLocation() { return pickupLocation; }
    public String getDropLocation() { return dropLocation; }
    public String getBusName() { return busName; }

    public void setDepartment(String department) { this.department = department; }
    public void setPickupLocation(String pickupLocation) { this.pickupLocation = pickupLocation; }
    public void setDropLocation(String dropLocation) { this.dropLocation = dropLocation; }
    public void setBusName(String busName) { this.busName = busName; }


    public abstract double calculateFee();

    public String basicInfo() {
        return "Name: " + getName() + "\n" +
                "ID: " + getId() + "\n" +
                "Dept: " + department + "\n" +
                "Pickup Location: " + pickupLocation + "\n" +
                "Drop Location: " + dropLocation + "\n" +
                "Bus Name: " + busName + "\n";
    }
}



class HallStudent extends Student {
    public HallStudent(String name, String id, String department,
                       String pickupLocation, String dropLocation, String busName) {
        super(name, id, department, pickupLocation, dropLocation, busName);
    }

    @Override
    public double calculateFee() {
        return 700.0;
    }
}

class NonHallStudent extends Student {
    public NonHallStudent(String name, String id, String department,
                          String pickupLocation, String dropLocation, String busName) {
        super(name, id, department, pickupLocation, dropLocation, busName);
    }

    @Override
    public double calculateFee() {
        return 1200.0;
    }
}



class Admin extends Person {
    public Admin(String name, String id) {
        super(name, id);
    }

    public boolean verifyStudent(Student s) {
        System.out.println("Admin verifying student: " + s.getName() + " (" + s.getId() + ")");

        System.out.println("Student verified and added to system.");
        return true;
    }

    public void resolveComplaint(Complaint c, String note) {
        c.setResolved(true);
        c.setAdminNote(note);
        System.out.println("Admin has resolved complaint of student ID " + c.getStudentId());
    }
}

class Driver extends Person {
    private String licenseNo;

    public Driver(String name, String id, String licenseNo) {
        super(name, id);
        this.licenseNo = licenseNo;
    }

    public String getLicenseNo() { return licenseNo; }

    public String info() {
        return "Driver: " + getName() + " (ID: " + getId() + ", License: " + licenseNo + ")";
    }
}


class Bus {
    private String busName;
    private String routeName;
    private Driver driver;

    public Bus(String busName, String routeName, Driver driver) {
        this.busName = busName;
        this.routeName = routeName;
        this.driver = driver;
    }

    public String getBusName() { return busName; }
    public String getRouteName() { return routeName; }
    public Driver getDriver() { return driver; }

    public String info() {
        return "Bus: " + busName + " | Route: " + routeName + " | " + driver.info();
    }


    public void trackBus() {
        System.out.println("Tracking " + busName + " on route " + routeName + " (GPS simulation)...");
    }
}

enum TripStatus {
    NOT_STARTED,
    IN_PROGRESS,
    COMPLETED
}



class Complaint {
    private String studentId;
    private String message;
    private boolean resolved;
    private String adminNote;

    public Complaint(String studentId, String message) {
        this.studentId = studentId;
        this.message = message;
        this.resolved = false;
        this.adminNote = "";
    }

    public String getStudentId() { return studentId; }
    public String getMessage() { return message; }
    public boolean isResolved() { return resolved; }
    public String getAdminNote() { return adminNote; }

    public void setResolved(boolean resolved) { this.resolved = resolved; }
    public void setAdminNote(String adminNote) { this.adminNote = adminNote; }
}



class TransportRecord {
    private Student student;
    private Payment payment;
    private double amountPaid;
    private Bus bus;
    private TripStatus tripStatus;
    private Complaint complaint; // optional

    public TransportRecord(Student student, Payment payment, double amountPaid, Bus bus) {
        this.student = student;
        this.payment = payment;
        this.amountPaid = amountPaid;
        this.bus = bus;
        this.tripStatus = TripStatus.NOT_STARTED;
    }

    public Student getStudent() { return student; }
    public Payment getPayment() { return payment; }
    public double getAmountPaid() { return amountPaid; }
    public Bus getBus() { return bus; }
    public TripStatus getTripStatus() { return tripStatus; }
    public Complaint getComplaint() { return complaint; }

    public void setTripStatus(TripStatus status) { this.tripStatus = status; }
    public void setComplaint(Complaint complaint) { this.complaint = complaint; }
}



class SimpleReport implements Reportable {
    @Override
    public void generateReport(List<TransportRecord> records) {
        System.out.println("\n===== Transport System Report =====");
        if (records.isEmpty()) {
            System.out.println("No records found.");
            return;
        }

        double total = 0.0;
        for (TransportRecord record : records) {
            Student s = record.getStudent();
            System.out.println("-----------------------------------");
            System.out.println(s.basicInfo());
            System.out.println(record.getBus().info());
            System.out.println("Fee Paid: " + record.getAmountPaid());
            System.out.println("Payment Method: " + record.getPayment().getPaymentInfo());
            System.out.println("Trip Status: " + record.getTripStatus());
            if (record.getComplaint() != null) {
                System.out.println("Complaint: " + record.getComplaint().getMessage());
                System.out.println("Resolved: " + record.getComplaint().isResolved());
                System.out.println("Admin Note: " + record.getComplaint().getAdminNote());
            }
            total += record.getAmountPaid();
        }
        System.out.println("-----------------------------------");
        System.out.println("Total Collected Fees: " + total);
        System.out.println("===== End of Report =====\n");
    }
}


public class UniversityTransportSystem {
    private static final String[] LOCATIONS = {
            "Mirpur",
            "Uttara",
            "Dhanmondi",
            "Savar Hall",
            "Daffodil International University"
    };

    private static final String[] BUS_NAMES = {
            "Sun Flower",
            "Rose",
            "City Rider",
            "Hello Bus",
            "DIU Express"
    };

    private List<TransportRecord> records = new ArrayList<>();
    private Map<String, TransportRecord> recordByStudentId = new HashMap<>();
    private Scanner scanner = new Scanner(System.in);
    private Admin admin;
    private List<Driver> drivers = new ArrayList<>();

    public static void main(String[] args) {
        UniversityTransportSystem uts = new UniversityTransportSystem();
        uts.setup();
        uts.run();
    }


    private void setup() {
        admin = new Admin("Main Admin", "A-01");
        drivers.add(new Driver("Rahim", "D-01", "LIC123"));
        drivers.add(new Driver("Karim", "D-02", "LIC456"));
        drivers.add(new Driver("Hasan", "D-03", "LIC789"));
        drivers.add(new Driver("Russel", "D-04", "LIC999"));
    }

    public void run() {
        int choice;
        do {
            System.out.println("\n===== University Transport System =====");
            System.out.println("1. Register Student for Transport");
            System.out.println("2. Show All Transport Records (Report)");
            System.out.println("3. Show Available Routes, Buses & Drivers");
            System.out.println("4. Start Trip (Student Boards Bus)");
            System.out.println("5. Complete Trip");
            System.out.println("6. Submit Complaint / Feedback");
            System.out.println("7. Admin Reviews & Resolves Complaints");
            System.out.println("0. Exit");
            System.out.print("Enter your choice: ");

            while (!scanner.hasNextInt()) {
                System.out.print("Please enter a valid number: ");
                scanner.next();
            }
            choice = scanner.nextInt();
            scanner.nextLine();

            switch (choice) {
                case 1 -> registerStudent();
                case 2 -> showReport();
                case 3 -> showRoutes();
                case 4 -> startTrip();
                case 5 -> completeTrip();
                case 6 -> submitComplaint();
                case 7 -> resolveComplaints();
                case 0 -> System.out.println("Exiting system. Goodbye!");
                default -> System.out.println("Invalid choice. Try again.");
            }
        } while (choice != 0);
    }

    private void showRoutes() {
        System.out.println("\nAvailable Pickup/Drop Locations, Bus Names & Drivers:");
        for (int i = 0; i < LOCATIONS.length; i++) {
            Driver d = drivers.get(i % drivers.size());
            System.out.println((i + 1) + ". Location: " + LOCATIONS[i] +
                    " -> Bus: " + BUS_NAMES[i] +
                    " -> Driver: " + d.info());
        }
    }


    private void registerStudent() {
        System.out.println("\n--- Student Registers for Transport ---");
        System.out.print("Enter Student Name: ");
        String name = scanner.nextLine();

        System.out.print("Enter Student ID: ");
        String id = scanner.nextLine();

        if (recordByStudentId.containsKey(id)) {
            System.out.println("This student is already registered.");
            return;
        }

        System.out.print("Enter Department: ");
        String department = scanner.nextLine();

        System.out.println("Select Pickup Location: ");
        showRoutes();
        int pickupIndex = readLocationChoice();
        String pickupLocation = LOCATIONS[pickupIndex];

        System.out.println("Select Drop Location: ");
        showRoutes();
        int dropIndex = readLocationChoice();
        String dropLocation = LOCATIONS[dropIndex];

        String busName = BUS_NAMES[pickupIndex];
        Driver assignedDriver = drivers.get(pickupIndex % drivers.size());
        Bus bus = new Bus(busName, pickupLocation + " - Campus", assignedDriver);

        System.out.println("Is the student a Hall Student or Non-Hall Student?");
        System.out.println("1. Hall Student");
        System.out.println("2. Non-Hall Student");
        int typeChoice = readIntChoice(1, 2);

        Student student;
        if (typeChoice == 1) {
            student = new HallStudent(name, id, department, pickupLocation, dropLocation, busName);
        } else {
            student = new NonHallStudent(name, id, department, pickupLocation, dropLocation, busName);
        }


        System.out.println("\n--- Admin Verification Step ---");
        boolean verified = admin.verifyStudent(student);
        if (!verified) {
            System.out.println("Student not verified. Registration failed.");
            return;
        }

        double fee = student.calculateFee();
        System.out.println("Calculated Transport Fee: " + fee);

        System.out.println("Select Payment Method:");
        System.out.println("1. bKash");
        System.out.println("2. Card");
        System.out.println("3. Cash");
        int payChoice = readIntChoice(1, 3);

        Payment payment;
        switch (payChoice) {
            case 1 -> payment = new BkashPayment();
            case 2 -> {
                System.out.print("Enter last 4 digits of card: ");
                String last4 = scanner.nextLine();
                payment = new CardPayment(last4);
            }
            default -> payment = new CashPayment();
        }

        payment.pay(fee);

        TransportRecord record = new TransportRecord(student, payment, fee, bus);
        records.add(record);
        recordByStudentId.put(student.getId(), record);

        System.out.println("\nStudent successfully registered.");
        System.out.println(bus.info());
    }



    private void startTrip() {
        System.out.print("Enter Student ID to start trip: ");
        String id = scanner.nextLine();

        TransportRecord record = recordByStudentId.get(id);
        if (record == null) {
            System.out.println("No record found for this ID.");
            return;
        }

        if (record.getTripStatus() == TripStatus.IN_PROGRESS) {
            System.out.println("Trip already in progress.");
            return;
        }
        if (record.getTripStatus() == TripStatus.COMPLETED) {
            System.out.println("Trip already completed.");
            return;
        }

        System.out.println("\n--- Student Boards Bus ---");
        record.setTripStatus(TripStatus.IN_PROGRESS);
        System.out.println(record.getStudent().getName() + " has boarded the bus.");
        System.out.println("Daily Bus Operation Begins.");
        record.getBus().trackBus();
    }

    private void completeTrip() {
        System.out.print("Enter Student ID to complete trip: ");
        String id = scanner.nextLine();

        TransportRecord record = recordByStudentId.get(id);
        if (record == null) {
            System.out.println("No record found for this ID.");
            return;
        }

        if (record.getTripStatus() == TripStatus.NOT_STARTED) {
            System.out.println("Trip has not started yet.");
            return;
        }
        if (record.getTripStatus() == TripStatus.COMPLETED) {
            System.out.println("Trip already completed.");
            return;
        }

        record.setTripStatus(TripStatus.COMPLETED);
        System.out.println("Trip completed for " + record.getStudent().getName());
    }



    private void submitComplaint() {
        System.out.print("Enter Student ID to submit complaint/feedback: ");
        String id = scanner.nextLine();

        TransportRecord record = recordByStudentId.get(id);
        if (record == null) {
            System.out.println("No record found for this ID.");
            return;
        }

        System.out.print("Enter your complaint or feedback: ");
        String msg = scanner.nextLine();

        Complaint complaint = new Complaint(id, msg);
        record.setComplaint(complaint);
        System.out.println("Complaint / feedback submitted. Admin will review.");
    }

    private void resolveComplaints() {
        System.out.println("\n--- Admin Complaint Review ---");
        boolean found = false;
        for (TransportRecord record : records) {
            Complaint c = record.getComplaint();
            if (c != null && !c.isResolved()) {
                found = true;
                System.out.println("Student ID: " + c.getStudentId());
                System.out.println("Message: " + c.getMessage());
                System.out.print("Enter admin note to resolve (or leave blank to skip): ");
                String note = scanner.nextLine();
                if (!note.isEmpty()) {
                    admin.resolveComplaint(c, note);
                }
            }
        }
        if (!found) {
            System.out.println("No pending complaints.");
        }
    }



    private int readLocationChoice() {
        int choice = readIntChoice(1, LOCATIONS.length);
        return choice - 1;
    }

    private int readIntChoice(int min, int max) {
        int value;
        while (true) {
            while (!scanner.hasNextInt()) {
                System.out.print("Please enter a number between " + min + " and " + max + ": ");
                scanner.next();
            }
            value = scanner.nextInt();
            scanner.nextLine();
            if (value >= min && value <= max) {
                return value;
            }
            System.out.print("Invalid choice. Enter a number between " + min + " and " + max + ": ");
        }
    }

    private void showReport() {
        Reportable report = new SimpleReport();
        report.generateReport(records);
    }
}

