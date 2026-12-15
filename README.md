# FullTimeEmployee.java

public class FullTimeEmployee extends Employee {

    private double bonus;

    // Constructor
    public FullTimeEmployee(int id, String name,
                            double basicSalary, double bonus) {
        super(id, name, basicSalary);
        this.bonus = bonus;
    }

    // Getter and Setter
    public double getBonus() {
        return bonus;
    }

    public void setBonus(double bonus) {
        this.bonus = bonus;
    }

    // Implement abstract method
    @Override
    public double calculateSalary() {
        return getBasicSalary() + bonus;
    }
}
