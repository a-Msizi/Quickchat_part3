# Quickchat_part3
package com.mycompany.quickchat_part3;
import java.io.FileWriter;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.ArrayList;
import java.util.Random;
import java.util.Scanner;

/**
 *QuickChat Part 3 - Store Data and Display Task Report
 * @author Student
 */
public class QuickChat_part3 {
    
     // Parallel arrays
    static ArrayList<String> sentMessagesArr     = new ArrayList<>();
    static ArrayList<String> sentRecipientsArr   = new ArrayList<>();
    static ArrayList<String> disregardedMessages = new ArrayList<>();
    static ArrayList<String> storedMessagesArr   = new ArrayList<>();
    static ArrayList<String> storedRecipientsArr = new ArrayList<>();
    static ArrayList<String> messageHashArr      = new ArrayList<>();
    static ArrayList<String> messageIDArr        = new ArrayList<>();

    static ArrayList<Message> sentMessages = new ArrayList<>();
    static int totalMessages = 0;
    static int choice;
    static int maxMessages = 2;

    // Login fields
    static String username;
    static String password;
    static String cellPhone;
    static String firstName;
    static String lastName;

    // =========================================================
    // MESSAGE CLASS
    // =========================================================
    static class Message {

        int messageNumber;
        String recipient;
        String message;
        String messageID;
        String messageHash;
        String flag;

        public Message(int messageNumber, String recipient, String message) {
            this.messageNumber = messageNumber;
            this.recipient = recipient;
            this.message = message;

            Random rand = new Random();
            long id = (long)(rand.nextDouble() * 9_000_000_000L) + 1_000_000_000L;
            this.messageID = String.valueOf(id);
            this.messageHash = createHash();
        }

        public String createHash() {
            String[] words = message.trim().split("\\s+");
            String firstWord = words[0].toUpperCase();
            String lastWord  = words[words.length - 1].toUpperCase();
            String prefix    = messageID.substring(0, 2);
            return prefix + ":" + words.length + ":" + firstWord + lastWord;
        }

        public String checkRecipientCell() {
            if (recipient.startsWith("+") && recipient.substring(1).matches("\\d{1,10}")) {
                return "Cell number successfully captured.";
            } else {
                return "Invalid cell number. Must start with + and be at most 10 digits.";
            }
        }

        public String validateMessageLength() {
            if (message.length() <= 250) {
                return "Message ready to send.";
            } else {
                return "Message exceeds 250 characters by " + (message.length() - 250) + " characters.";
            }
        }

        public String sentMessage(int option) {
            switch (option) {
                case 1:
                    flag = "Sent";
                    sentMessages.add(this);
                    sentMessagesArr.add(message);
                    sentRecipientsArr.add(recipient);
                    messageHashArr.add(messageHash);
                    messageIDArr.add(messageID);
                    totalMessages++;
                    return "Message successfully sent.";

                case 2:
                    flag = "Disregard";
                    disregardedMessages.add(message);
                    messageHashArr.add(messageHash);
                    messageIDArr.add(messageID);
                    return "Message disregarded.";

                case 3:
                    flag = "Stored";
                    storedMessagesArr.add(message);
                    storedRecipientsArr.add(recipient);
                    messageHashArr.add(messageHash);
                    messageIDArr.add(messageID);
                    storeMessage();
                    return "Message successfully stored.";

                default:
                    return "Invalid option.";
            }
        }

        public void printMessages() {
            System.out.println("\n===== MESSAGE DETAILS =====");
            System.out.println("Message ID: "   + messageID);
            System.out.println("Message Hash: " + messageHash);
            System.out.println("Recipient: "    + recipient);
            System.out.println("Message: "      + message);
        }

        public void storeMessage() {
            try {
                FileWriter writer = new FileWriter("storedMessages.json", true);
                writer.write("{\n");
                writer.write("\"MessageID\":\""   + messageID   + "\",\n");
                writer.write("\"MessageHash\":\"" + messageHash + "\",\n");
                writer.write("\"Recipient\":\""   + recipient   + "\",\n");
                writer.write("\"Message\":\""     + message     + "\"\n");
                writer.write("}\n");
                writer.close();
            } catch (IOException e) {
                System.out.println("Error writing to file: " + e.getMessage());
            }
        }
    }

    // =========================================================
    // LOGIN METHODS (from Part 1)
    // =========================================================

    static boolean checkUserName() {
        return username.contains("_") && username.length() <= 5;
    }

    static boolean checkPasswordComplexity() {
        if (password.length() < 8) return false;
        boolean hasCapital = false, hasNumber = false, hasSpecial = false;
        for (char c : password.toCharArray()) {
            if      (c >= 'A' && c <= 'Z')          hasCapital = true;
            else if (c >= '0' && c <= '9')           hasNumber  = true;
            else if (!Character.isLetterOrDigit(c))  hasSpecial = true;
        }
        return hasCapital && hasNumber && hasSpecial;
    }

    static boolean checkCellPhoneNumber() {
        if (!cellPhone.startsWith("+27")) return false;
        int digitCount = 0;
        for (int i = 3; i < cellPhone.length(); i++) {
            if (Character.isDigit(cellPhone.charAt(i))) digitCount++;
        }
        return digitCount >= 1 && digitCount <= 10;
    }

    static String registerUser(String user, String pass, String phone) {
        username  = user;
        password  = pass;
        cellPhone = phone;
        if (!checkUserName())
            return "Username is not correctly formatted; please ensure that your username contains an underscore and is no more than five characters in length.";
        if (!checkPasswordComplexity())
            return "Password is not correctly formatted; please ensure that the password contains at least eight characters, a capital letter, a number, and a special character.";
        if (!checkCellPhoneNumber())
            return "Cell phone number incorrectly formatted or does not contain international code.";
        return "Username successfully captured.";
    }

    static boolean loginUser(String enteredUser, String enteredPass) {
        return username.equals(enteredUser) && password.equals(enteredPass);
    }

    static String returnLoginStatus(boolean loginSuccess) {
        if (loginSuccess)
            return "Welcome " + firstName + " " + lastName + ", it is great to see you again.";
        return "Username or password incorrect, please try again.";
    }

    // =========================================================
    // PART 3 FEATURES
    // =========================================================

    // 2a. Display sender & recipient of all stored messages
    public static String displayStoredSendersRecipients() {
        if (storedMessagesArr.isEmpty()) {
            return "No stored messages found.";
        }
        StringBuilder sb = new StringBuilder("===== Stored Messages – Sender & Recipient =====\n");
        for (int i = 0; i < storedMessagesArr.size(); i++) {
            sb.append("Message ").append(i + 1).append(":\n");
            sb.append("  Recipient : ").append(storedRecipientsArr.get(i)).append("\n");
            sb.append("  Message   : ").append(storedMessagesArr.get(i)).append("\n");
        }
        return sb.toString();
    }

    // 2b. Display the longest message (sent + stored)
    public static String displayLongestMessage() {
        ArrayList<String> all = new ArrayList<>();
        all.addAll(sentMessagesArr);
        all.addAll(storedMessagesArr);
        if (all.isEmpty()) return "No messages available.";

        String longest = all.get(0);
        for (String msg : all) {
            if (msg.length() > longest.length()) longest = msg;
        }
        return "Longest message: \"" + longest + "\"";
    }

    // 2c. Search for a message by ID
    public static String searchByMessageID(String searchID) {
        for (int i = 0; i < messageIDArr.size(); i++) {
            if (messageIDArr.get(i).equals(searchID)) {
                if (i < sentMessagesArr.size()) {
                    return "Recipient: " + sentRecipientsArr.get(i)
                         + "\nMessage: "  + sentMessagesArr.get(i);
                }
                int si = i - sentMessagesArr.size();
                if (si >= 0 && si < storedMessagesArr.size()) {
                    return "Recipient: " + storedRecipientsArr.get(si)
                         + "\nMessage: "  + storedMessagesArr.get(si);
                }
            }
        }
        return "Message ID not found.";
    }

    // 2d. Search messages for a particular recipient
    public static String searchByRecipient(String searchRecipient) {
        StringBuilder sb = new StringBuilder();
        boolean found = false;

        for (int i = 0; i < sentMessagesArr.size(); i++) {
            if (sentRecipientsArr.get(i).equals(searchRecipient)) {
                sb.append("\"").append(sentMessagesArr.get(i)).append("\"\n");
                found = true;
            }
        }
        for (int i = 0; i < storedMessagesArr.size(); i++) {
            if (storedRecipientsArr.get(i).equals(searchRecipient)) {
                sb.append("\"").append(storedMessagesArr.get(i)).append("\"\n");
                found = true;
            }
        }
        if (!found) return "No messages found for recipient: " + searchRecipient;
        return sb.toString().trim();
    }

    // 2e. Delete a message using its hash
    public static String deleteMessageByHash(String hash) {
        for (int i = 0; i < messageHashArr.size(); i++) {
            if (messageHashArr.get(i).equalsIgnoreCase(hash)) {

                if (i < sentMessagesArr.size()) {
                    String removed = sentMessagesArr.remove(i);
                    sentRecipientsArr.remove(i);
                    messageHashArr.remove(i);
                    messageIDArr.remove(i);
                    return "Message: \"" + removed + "\" successfully deleted.";
                }

                int si = i - sentMessagesArr.size();
                if (si >= 0 && si < storedMessagesArr.size()) {
                    String removed = storedMessagesArr.remove(si);
                    storedRecipientsArr.remove(si);
                    messageHashArr.remove(i);
                    messageIDArr.remove(i);
                    deleteFromJSONFile(hash);
                    return "Message: \"" + removed + "\" successfully deleted.";
                }

                if (!disregardedMessages.isEmpty()) {
                    String removed = disregardedMessages.remove(0);
                    messageHashArr.remove(i);
                    messageIDArr.remove(i);
                    return "Message: \"" + removed + "\" successfully deleted.";
                }
            }
        }
        return "Hash not found. No message deleted.";
    }

    private static void deleteFromJSONFile(String hash) {
        try {
            java.io.File file = new java.io.File("storedMessages.json");
            if (!file.exists()) return;

            String content = new String(Files.readAllBytes(Paths.get("storedMessages.json")));
            String[] entries = content.split("(?<=\\})\n");
            StringBuilder updated = new StringBuilder();

            for (String entry : entries) {
                if (!entry.contains("\"MessageHash\":\"" + hash + "\"")) {
                    updated.append(entry).append("\n");
                }
            }

            FileWriter fw = new FileWriter("storedMessages.json", false);
            fw.write(updated.toString());
            fw.close();
        } catch (IOException e) {
            System.out.println("Error updating JSON file: " + e.getMessage());
        }
    }

    // 2f. Display full message report
    public static String displayMessageReport() {
        if (sentMessagesArr.isEmpty()) return "No sent messages to report.";
        StringBuilder sb = new StringBuilder("===== Message Report =====\n");
        for (int i = 0; i < sentMessagesArr.size(); i++) {
            sb.append("─────────────────────────────\n");
            sb.append("Message Hash : ").append(i < messageHashArr.size() ? messageHashArr.get(i) : "N/A").append("\n");
            sb.append("Recipient    : ").append(sentRecipientsArr.get(i)).append("\n");
            sb.append("Message      : ").append(sentMessagesArr.get(i)).append("\n");
        }
        sb.append("─────────────────────────────\n");
        return sb.toString();
    }

    // Load stored messages from JSON at startup
    public static void loadStoredMessagesFromJSON() {
        java.io.File file = new java.io.File("storedMessages.json");
        if (!file.exists()) return;
        try {
            String content = new String(Files.readAllBytes(Paths.get("storedMessages.json")));
            String[] lines = content.split("\n");
            String id = "", hash = "", recip = "", msg = "";

            for (String line : lines) {
                line = line.trim();
                if      (line.startsWith("\"MessageID\""))   id    = extractValue(line);
                else if (line.startsWith("\"MessageHash\"")) hash  = extractValue(line);
                else if (line.startsWith("\"Recipient\""))   recip = extractValue(line);
                else if (line.startsWith("\"Message\""))     msg   = extractValue(line);
                else if (line.equals("}")) {
                    if (!msg.isEmpty() && !storedMessagesArr.contains(msg)) {
                        storedMessagesArr.add(msg);
                        storedRecipientsArr.add(recip);
                        if (!messageHashArr.contains(hash)) messageHashArr.add(hash);
                        if (!messageIDArr.contains(id))     messageIDArr.add(id);
                    }
                    id = ""; hash = ""; recip = ""; msg = "";
                }
            }
        } catch (IOException e) {
            System.out.println("Error reading stored messages: " + e.getMessage());
        }
    }

    private static String extractValue(String line) {
        int start = line.indexOf("\":\"") + 3;
        int end   = line.lastIndexOf("\"");
        if (start < 3 || end <= start) return "";
        return line.substring(start, end);
    }

    // =========================================================
    // MENU METHODS
    // =========================================================

    public static void startMessaging(Scanner scanner) {
        do {
            System.out.println("\n===== QUICK CHAT =====");
            System.out.println("1) Send Messages");
            System.out.println("2) Show Recently Sent Messages");
            System.out.println("3) Quit");
            System.out.println("4) Stored Messages");
            System.out.print("Choose option: ");
            choice = scanner.nextInt();
            scanner.nextLine();

            switch (choice) {
                case 1:
                    sendMessagesMenu(scanner);
                    break;
                case 2:
                    if (sentMessages.isEmpty()) {
                        System.out.println("No sent messages yet.");
                    } else {
                        for (Message m : sentMessages) m.printMessages();
                    }
                    break;
                case 3:
                    System.out.println("Goodbye!");
                    break;
                case 4:
                    storedMessagesMenu(scanner);
                    break;
                default:
                    System.out.println("Invalid choice.");
            }
        } while (choice != 3);
    }

    private static void sendMessagesMenu(Scanner scanner) {
        for (int i = 1; i <= maxMessages; i++) {
            System.out.println("\nMessage " + i);
            System.out.print("Enter recipient number: ");
            String recipient = scanner.nextLine();
            System.out.print("Enter message: ");
            String text = scanner.nextLine();

            Message msg = new Message(i, recipient, text);
            System.out.println(msg.checkRecipientCell());
            System.out.println(msg.validateMessageLength());

            if (!msg.validateMessageLength().equals("Message ready to send.")) continue;
            if (!msg.checkRecipientCell().equals("Cell number successfully captured.")) continue;

            System.out.println("\nChoose option:");
            System.out.println("1) Send Message");
            System.out.println("2) Disregard Message");
            System.out.println("3) Store Message");

            int sendOption = scanner.nextInt();
            scanner.nextLine();

            System.out.println(msg.sentMessage(sendOption));
            if (sendOption == 1) msg.printMessages();
        }
        System.out.println("\nTotal messages sent: " + totalMessages);
    }

    private static void storedMessagesMenu(Scanner scanner) {
        boolean back = false;
        while (!back) {
            System.out.println("\n===== STORED MESSAGES MENU =====");
            System.out.println("a) Display sender & recipient of all stored messages");
            System.out.println("b) Display the longest message");
            System.out.println("c) Search for a message by ID");
            System.out.println("d) Search messages for a particular recipient");
            System.out.println("e) Delete a message using its hash");
            System.out.println("f) Display message report");
            System.out.println("x) Back to main menu");
            System.out.print("Choose: ");

            String opt = scanner.nextLine().trim().toLowerCase();
            switch (opt) {
                case "a": System.out.println(displayStoredSendersRecipients()); break;
                case "b": System.out.println(displayLongestMessage());          break;
                case "c":
                    System.out.print("Enter message ID: ");
                    System.out.println(searchByMessageID(scanner.nextLine().trim()));
                    break;
                case "d":
                    System.out.print("Enter recipient number: ");
                    System.out.println(searchByRecipient(scanner.nextLine().trim()));
                    break;
                case "e":
                    System.out.print("Enter message hash: ");
                    System.out.println(deleteMessageByHash(scanner.nextLine().trim()));
                    break;
                case "f": System.out.println(displayMessageReport()); break;
                case "x": back = true;                                 break;
                default:  System.out.println("Invalid option.");
            }
        }
    }

    // =========================================================
    // MAIN METHOD
    // =========================================================
    
    
    public static void main(String[] args) {
    Scanner scanner = new Scanner(System.in);

        System.out.println("=== REGISTRATION ===");
        System.out.print("First name: ");
        firstName = scanner.nextLine();
        System.out.print("Last name: ");
        lastName = scanner.nextLine();
        System.out.print("Username (max 5 chars, must contain _): ");
        String user = scanner.nextLine();
        System.out.print("Password (min 8 chars, 1 capital, 1 number, 1 special): ");
        String pass = scanner.nextLine();
        System.out.print("Cell phone (e.g. +27831234567): ");
        String phone = scanner.nextLine();

        String regResult = registerUser(user, pass, phone);
        System.out.println(regResult);

        if (regResult.equals("Username successfully captured.")) {
            System.out.println("Password successfully captured.");
            System.out.println("Cell phone number successfully added.");

            System.out.println("\n=== LOGIN ===");
            System.out.print("Username: ");
            String loginUser = scanner.nextLine();
            System.out.print("Password: ");
            String loginPass = scanner.nextLine();

            boolean success = loginUser(loginUser, loginPass);
            System.out.println(returnLoginStatus(success));

            if (success) {
                loadStoredMessagesFromJSON();
                startMessaging(scanner);
            }
        }
        scanner.close();
    }
}   
