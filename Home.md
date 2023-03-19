```mermaid
classDiagram
    class Hero {
        -name: String
        +fight(): void
        +makePromise(): void
    }
    class ElderlyCouple {
        -name: String
        +support(): void
        +findPeach(): void
    }
    class Demon {
        -name: String
        +attack(): void
        +surrender(): void
        +giveTreasure(): void
    }
    class Animal {
        -name: String
        +help(): void
        +askForKibiDango(): void
    }
    class Treasure {
        -name: String
    }
    class KibiDango {
        -name: String
    }
    class Peach {
        -name: String
    }
    
    Hero --|> ElderlyCouple : supported by
    Hero --|> Animal : helped by
    Hero --|> Demon : fights
    Hero --|> Treasure : receives
    Hero --|> Peach : born from
    Animal --|> KibiDango : receives
    ElderlyCouple --|> Peach : finds
```