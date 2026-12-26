
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

/**
 * Clock class responsible for maintaining
 * and displaying the current time.
 */
public class Clock {

    // Shared variable accessed by multiple threads
    private volatile String currentTime;

    // Formatter for date and time
    private final DateTimeFormatter formatter =
            DateTimeFormatter.ofPattern("HH:mm:ss dd-MM-yyyy");

    /**
     * Updates the current time continuously.
     */
    public void updateTime() {

        while (true) {

            currentTime = LocalDateTime.now().format(formatter);

            try {
                Thread.sleep(500);
            }
            catch (InterruptedException e) {

                System.out.println("Background update thread interrupted.");

                Thread.currentThread().interrupt();

                break;
            }
        }
    }

    /**
     * Prints the updated time continuously.
     */
    public void displayTime() {

        while (true) {

            System.out.println(
                    "Display Thread [" +
                    Thread.currentThread().getPriority() +
                    "] -> " + currentTime);

            try {
                Thread.sleep(1000);
            }
            catch (InterruptedException e) {

                System.out.println("Display thread interrupted.");

                Thread.currentThread().interrupt();

                break;
            }
        }
    }

    public static void main(String[] args) {

        Clock clock = new Clock();

        // Thread for updating time
        Thread updateThread = new Thread(() -> {
            clock.updateTime();
        });

        // Thread for displaying time
        Thread displayThread = new Thread(() -> {
            clock.displayTime();
        });

        // Assign priorities
        updateThread.setPriority(Thread.MIN_PRIORITY);   // 1
        displayThread.setPriority(Thread.MAX_PRIORITY);  // 10

        // Start threads
        updateThread.start();
        displayThread.start();
    }
}
