import javax.swing.JOptionPane;
abstract class WaterTank {
    protected int capacity;
    protected int currentWaterLevel;
    
    public WaterTank(int capacity) {
        this.capacity = capacity;
        this.currentWaterLevel = 0;
    }

    public abstract void fillTank(int liters);
    public abstract void useWater(int liters);
    public abstract String checkStatus();
    
    public int getCurrentWaterLevel() {
        return currentWaterLevel;
    }
    
    public int getCapacity() {
        return capacity;
    }
    
    public boolean isFull() {
        return currentWaterLevel >= capacity;
    }

    public boolean isEmpty() {
        return currentWaterLevel <= 0;
    }
}

class HomeTank extends WaterTank {
    public HomeTank() {
        super(200); // Home tank capacity: 200 liters
    }
    
    @Override
    public void fillTank(int liters) {
        if (liters > 0) {
            currentWaterLevel += liters;
            if (currentWaterLevel > capacity) {
                currentWaterLevel = capacity;
            }
        }
    }
    
    @Override
    public void useWater(int liters) {
        if (liters > 0) {
            currentWaterLevel -= liters;
            if (currentWaterLevel < 0) {
                currentWaterLevel = 0;
            }
        }
    }
    
    @Override
    public String checkStatus() {
        if (currentWaterLevel <= 0) {
            return "Empty";
        } else if (currentWaterLevel >= capacity) {
            return "Full";
        } else {
            return "In Use";
        }
    }
}

class BuildingTank extends WaterTank {
    public BuildingTank() {
        super(1000); // Building tank capacity: 1000 liters
    }
    
    @Override
    public void fillTank(int liters) {
        if (liters > 0) {
            currentWaterLevel += liters;
            if (currentWaterLevel > capacity) {
                currentWaterLevel = capacity;
            }
        }
    }
    
    @Override
    public void useWater(int liters) {
        if (liters > 0) {
            currentWaterLevel -= liters;
            if (currentWaterLevel < 0) {
                currentWaterLevel = 0;
            }
        }
    }
    
    @Override
    public String checkStatus() {
        if (currentWaterLevel <= 0) {
            return "Empty";
        } else if (currentWaterLevel >= capacity) {
            return "Full";
        } else {
            return "In Use";
        }
    }
}

public class WaterTankProgram {
    public static void main(String[] args) {
        String[] options = {"HomeTank", "BuildingTank"};
        int choice = JOptionPane.showOptionDialog(
            null,
            "Enter type of tank:",
            "Water Tank Program",
            JOptionPane.DEFAULT_OPTION,
            JOptionPane.QUESTION_MESSAGE,
            null,
            options,
            options[0]
        );
        
        WaterTank tank;
        
        if (choice == 0) {
            tank = new HomeTank();
            JOptionPane.showMessageDialog(null, "HomeTank selected (200 liters capacity)");
        } else {
            tank = new BuildingTank();
            JOptionPane.showMessageDialog(null, "BuildingTank selected (1000 liters capacity)");
        }
        
        boolean programRunning = true;
        
        while (programRunning) {
            String[] operations = {"Fill Tank", "Use Water", "Check Status", "Exit"};
            int operationChoice = JOptionPane.showOptionDialog(
                null,
                "Choose operation:",
                "Water Tank Operations",
                JOptionPane.DEFAULT_OPTION,
                JOptionPane.QUESTION_MESSAGE,
                null,
                operations,
                operations[0]
            );
            
            switch (operationChoice) {
                case 0: // Fill Tank
                    String fillInput = JOptionPane.showInputDialog(
                        "Enter liters to fill:"
                    );
                    if (fillInput != null) {
                        try {
                            int liters = Integer.parseInt(fillInput);
                            tank.fillTank(liters);
                            String message = liters + " liters added. Current level: " +
                                            tank.getCurrentWaterLevel() + "/" + tank.getCapacity();
                            JOptionPane.showMessageDialog(null, message);
                        } catch (NumberFormatException e) {
                            JOptionPane.showMessageDialog(null, "Invalid input! Please enter a number.");
                        }
                    }
                    break;
                    
                case 1: // Use Water
                    String useInput = JOptionPane.showInputDialog(
                        "Enter liters to use:"
                    );
                    if (useInput != null) {
                        try {
                            int liters = Integer.parseInt(useInput);
                            tank.useWater(liters);
                            String message = liters + " liters used. Current level: " +
                                            tank.getCurrentWaterLevel() + "/" + tank.getCapacity();
                            JOptionPane.showMessageDialog(null, message);
                        } catch (NumberFormatException e) {
                            JOptionPane.showMessageDialog(null, "Invalid input! Please enter a number.");
                        }
                    }
                    break;
                    
                case 2: // Check Status
                    String status = tank.checkStatus();
                    String statusMessage = "Tank Status: " + status + "\n" +
                                          "Current level: " + tank.getCurrentWaterLevel() + "/" + tank.getCapacity();
                    JOptionPane.showMessageDialog(null, statusMessage);
                    break;
                    
                case 3: // Exit
                    programRunning = false;
                    JOptionPane.showMessageDialog(null, "Program ended by user.");
                    break;
                    
                default:
                    programRunning = false;
                    break;
            }
            
            // Check if tank is full or empty to end program
            if (tank.isFull()) {
                JOptionPane.showMessageDialog(null, "Tank is Full! Program ended.");
                programRunning = false;
            } else if (tank.isEmpty()) {
                JOptionPane.showMessageDialog(null, "Tank is Empty! Program ended.");
                programRunning = false;
            }
        }
    }
}
