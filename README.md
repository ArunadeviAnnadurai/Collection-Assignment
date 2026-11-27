[StudentMarks.java](https://github.com/user-attachments/files/35531697/StudentMarks.java)
# Collection-Assignment
package com.java.basics;

import java.util.ArrayList;
import java.util.List;

public class StudentMarks {
    public static void main(String[] args) {
        List<Integer> marks = new ArrayList<>();

        marks.add(85);
        marks.add(92);
        marks.add(78);
        marks.add(85); // duplicate mark allowed
        marks.add(95);
        marks.add(88);

        System.out.println("All Student Marks: " + marks);
        System.out.println("Mark at index 3: " + marks.get(3));
    }
}


[MusicPlayer.java](https://github.com/user-attachments/files/35531733/MusicPlayer.java)
package com.java.basics;

import java.util.LinkedList;

public class MusicPlayer{
    public static void main(String[] args) {
        LinkedList<String> songs = new LinkedList<>();

        songs.add("Song 1");
        songs.add("Song 2");
        songs.add("Song 3");
        songs.add("Song 4");
        songs.add("Song 5");

        songs.addFirst("Intro Song");
        String removedSong = songs.removeLast();

        System.out.println("Removed Song from End: " + removedSong);
        System.out.println("Current Playlist: " + songs);
        System.out.println("First Song: " + songs.getFirst());
    }
}


[StudentRecords.java](https://github.com/user-attachments/files/35531755/StudentRecords.java)

package com.java.basics;

import java.util.Vector;

public class StudentRecords {
    public static void main(String[] args) {
        Vector<String> students = new Vector<>();

        students.add("ID 1 - Arun");
        students.add("ID 2 - Priya");
        students.add("ID 3 - Karthik");
        students.add("ID 4 - Divya");
        students.add("ID 5 - Meena");
        students.add("ID 6 - Suresh");

        System.out.println("Synchronized Student Records: " + students);
        System.out.println("Record at index 1: " + students.get(1));
    }
}


[Uploading RegistrationEmailSet.java…]()
[RegistrationEmailSet.java](https://github.com/user-attachments/files/35531769/RegistrationEmailSet.java)
package com.java.basics;

import java.util.HashSet;
import java.util.Set;

public class RegistrationEmailSet {
    public static void main(String[] args) {
        Set<String> emails = new HashSet<>();

        emails.add("arun@gmail.com");
        emails.add("priya@gmail.com");
        emails.add("karthik@gmail.com");
        emails.add("divya@gmail.com");
        emails.add("meena@gmail.com");

        boolean isAdded = emails.add("arun@gmail.com"); // duplicate ignored

        System.out.println("Duplicate email added? " + isAdded);
        System.out.println("Registered Emails: " + emails);
    }
}

[TextEditor.java](https://github.com/user-attachments/files/35531791/TextEditor.java)
package com.java.basics;

import java.util.ArrayDeque;
import java.util.Deque;

public class TextEditor {
    public static void main(String[] args) {
        Deque<String> operations = new ArrayDeque<>();

        operations.push("Typed Heading");
        operations.push("Wrote Intro");
        operations.push("Added Bullet List");
        operations.push("Inserted Image");
        operations.push("Formatted Bold");
        operations.push("Saved Draft");

        System.out.println("All Operations (Top = Latest): " + operations);
        System.out.println("Latest Operation (Undo): " + operations.pop());
        System.out.println("Next Latest Operation: " + operations.pop());
    }
}



