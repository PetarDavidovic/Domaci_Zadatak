# Domaci Zadatak iz tehnicke dokumentacije

# Zadatak

Program koji na osnovu unete duzine dijagonale kvadrata d izracunava povrsinu P.

$P = \frac{d^2}{2}$





	​
<img width="757" height="1297" alt="algoritam" src="https://github.com/user-attachments/assets/b80f85d1-6834-4370-9471-38d6fc6893dc" />


# Resenje
```
using System;

class Program
{
    static void Main()
    {
        Console.Write("Unesi d: ");
        double d = double.Parse(Console.ReadLine());

        double P = (Math.Pow(d, 2)) / 2;

        Console.WriteLine($"P = {P}");
    }
}
```

### Test primeri

Test primer 1:

```
Unesi d: 12
P = 72

C:\Users\profesor-06\source\repos\ConsoleApp2\ConsoleApp2\bin\Debug\net8.0\ConsoleApp2.exe (process 8384) exited with code 0 (0x0).
To automatically close the console when debugging stops, enable Tools->Options->Debugging->Automatically close the console when debugging stops.
Press any key to close this window . . .
```

Test primer 2:

```
Unesi d: 4
P = 8

C:\Users\profesor-06\source\repos\ConsoleApp2\ConsoleApp2\bin\Debug\net8.0\ConsoleApp2.exe (process 8592) exited with code 0 (0x0).
To automatically close the console when debugging stops, enable Tools->Options->Debugging->Automatically close the console when debugging stops.
Press any key to close this window . . .
```
### Objekti
| Redni Broj | Promenljiva | Tip promenljive |
|------------|-------------|------------------|
| 1          | d           | double           |
| 2          | P           | double           |
