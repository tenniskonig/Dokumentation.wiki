## 1. View Penalties
### 1.1 Brief Description
This Use-case allows every visitor of the website to read the rules of Tenniskönig.
So everybody can have a look on them.

## 2. Flow of Events

### 2.1 Basic Flow

UML Diagram:

![UML][]

[Narrative](https://github.com/Marv1104/Tenniskoenig/blob/master/src/test/resources/viewRules.feature):
```gherkin 
Feature: viewRules

  As a User
  I Want to read the rules of tenniskoenig

  Scenario: view the rules
    Given I am on the hompepage
    When I click on element having id "viewRules"
    Then I am on the rules page
    And element having id "rules" should be present
```

### 2.2 Mock-Up

![MUP][]
 
## 3. Special Requirements
n/a

## 4. Preconditions
User has to be logged in, in order to view their played games.
The user played games before.
 
## 5. Postconditions
n/a

## 6. Extension Points

You can find our SRS here: [Wiki-Home](https://github.com/tenniskonig/Dokumentation/wiki)

[UML]: https://github.com/tenniskonig/Dokumentation/blob/master/use-case_mockup/viewRules/UCRules.png "UML Diagram"
[MUP]: https://github.com/tenniskonig/Dokumentation/blob/master/use-case_mockup/viewRules/MUPRules.png "Mockup"