Coding CRUDs is now easier!
Just make sure that your object implements `me.anjoismysign.anjo.crud.Crudable`

Here an example "**Person**"
```
public class Person implements Crudable {
    private final byte gender;
    private final String firstName, lastName;
    private final int covidVaccines;
    private final UUID uuid;

    public static Person build(String id) {
        AnjoPane pane = AnjoPane.build(Arrays.asList(new AnjoTextField("First name"),
                new AnjoTextField("Last name"),
                new AnjoComboBox("Gender", new JComboBox<>(new String[]{"MALE", "FEMALE", "OTHER"})),
                new AnjoTextField("Covid vaccines")
                        .addColorToText(TextInputType.INTEGER, Color.RED, false)
                        .addColorToText(TextInputType.INTEGER, Color.BLACK, true)), "PERSON BUILDER", -1, null);
        String firstName = pane.getTextFieldText(0);
        String lastName = pane.getTextFieldText(1);
        byte gender;
        String genderSelection = pane.getComboBoxText(2);
        switch (genderSelection) {
            case "MALE" -> gender = 0;
            case "FEMALE" -> gender = 1;
            default -> gender = 2;
        }
        IntegerResult vaccinesResult = pane.getInteger(3);
        if (!vaccinesResult.isValid())
            return Person.build();
        int covidVaccines = vaccinesResult.value();
        if (covidVaccines < 0)
            covidVaccines = 0;
        return new Person(gender, firstName, lastName, covidVaccines, id);
    }

    private Person(byte gender, String firstName, String lastName, int covidVaccines, String id) {
        this.gender = gender;
        this.firstName = firstName;
        this.lastName = lastName;
        this.covidVaccines = covidVaccines;
        this.uuid = UUID.fromString(id);
    }

    public byte getGender() {
        return gender;
    }

    public String getFirstName() {
        return firstName;
    }

    public String getLastName() {
        return lastName;
    }

    public int getCovidVaccines() {
        return covidVaccines;
    }

    public UUID getUuid() {
        return uuid;
    }

    @Override
    public String getIdentification() {
        return uuid.toString();
    }

    public String genderAsText() {
        switch (gender) {
            case 0 -> {
                return "MALE";
            }
            case 1 -> {
                return "FEMALE";
            }
            default -> {
                return "OTHER";
            }
        }
    }
}
```

Then all we need to do is pass it to CrudManagerBuilder with the required arguments 🧘🏻

Here next example, which creates, updates, reads and deletes!

```
public class HelloCrud {

    public static void main(String[] args) {
        SQLCrudManager<Person> manager = CrudManagerBuilder.SQLITE("people", new File(System.getProperty("user.home"), "Desktop"),
                "data", "ID", 36, "PERSON", Person::build, null); //providing a null Logger will disable logging actions
        Person person = manager.createAndRegister();
        //manager.update(person, 0);
        manager.update(person); // By not providing 'version' parameter, will default it to '0'
        List<String> identifications = new ArrayList<>();
        manager.forEachRecord(record -> identifications.add(record.getIdentification()));
        String first = identifications.get(0);
        Person found = manager.read(first);
        System.out.println("First name: " + found.getFirstName() + "\n" +
                "Last name: " + found.getLastName() + "\n" +
                "Gender: " + found.genderAsText() + "\n" +
                "Covid vaccines: " + found.getCovidVaccines() + "\n" +
                "Identification: " + found.getIdentification());
        manager.delete(first);
        manager.forEachRecord(record -> {
            if (record.getIdentification().equals(first))
                System.out.println("If you don't see this message, the record was deleted successfully.");
        });
    }
}
```

Here the output:

<details>
  <summary>Text</summary>
  
  ```
  [main] INFO com.zaxxer.hikari.HikariDataSource - HikariPool-1 - Starting...
  [main] INFO com.zaxxer.hikari.pool.HikariPool - HikariPool-1 - Added connection org.sqlite.jdbc4.JDBC4Connection@7364985f
  [main] INFO com.zaxxer.hikari.HikariDataSource - HikariPool-1 - Start completed.
  Warning: the fonts "Times" and "Times" are not available for the Java logical font "Serif", which may have unexpected appearance or behavior. Re-enable the "Times" font to remove this warning.
  First name: Luis
  Last name: Benavides-Naranjo
  Gender: MALE
  Covid vaccines: 2
  Identification: 8246546d-bb43-4c3c-b5d5-cae2f6c9917e

  Process finished with exit code 0
```
  
</details>

<img width="1126" alt="Screen Shot 2022-12-27 at 1 06 53 AM" src="https://user-images.githubusercontent.com/25514360/209619628-083a5b3d-ec48-48e0-81b0-d4ed1598c932.png">