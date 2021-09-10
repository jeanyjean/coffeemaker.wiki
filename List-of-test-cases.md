## CoffeeMaker Class's Test Cases:
| ID | Name | Description | Requirement ID |
| :---| :---  | :--- | :--: |
| 1   | testAddOneRecipe()  | Test adding one recipe to the Coffee Maker   | 2 |
| 2   | testAddRecipeMoreThanThree()       | Test adding more than three recipe to the Coffee Maker      | 2 |
| 3   | testAddNewRecipeWithNonIntegerPrice()     | Test adding new recipe with a non integer as a price      | 2 |
| 4   | testAddNewRecipeWithSameName()     | Test adding recipe with the same name      | 2 |
| 5   | testDeleteRecipe()    | Test deleting a recipe in Coffee Maker     | 3 |
| 6   | testDeleteRecipeOutOfRange()   | Test deleting a recipe at an index that is out of range | 3 |
| 7   | testDeleteRecipeAtNegativeNumber()   | Test deleting a recipe at an index that is a negative number | 3 |
| 8   | testEditRecipeNameMustNotChange()    | Test that when editing a recipe, the name of the recipe must not change | 4 |
| 9   | testEditRecipeOutOfRange()    | Test editing a recipe at an index that is out of range      | 4 |
| 10  | testEditRecipeAtNegativeNumber()   | Test editing a recipe at an index that is a negative number    | 4 |
| 11  | testAddInventoryPositiveNumber()   | Test adding to the inventory with positive number value     | 5 |
| 12  | testAddInventoryNegativeNumber()   | Test adding to the inventory with negative number value       | 5 |
| 13  | testCheckInventory()  | Test if the inventory will be updated correctly      | 6 |
| 14  | testPurchaseBeverageWithEnoughMoney()  | Test purchasing a beverage with just enough money      | 7 |
| 15  | testPurchaseBeverageWithMoreThanEnoughMoney()  | Test purchasing a beverage with more than enough money      | 7 |
| 16  | testPurchaseBeverageWithNotEnoughMoney()  | Test purchasing a beverage with less than enough money      | 7 |
| 17  | testPurchaseBeverageInventoryWithEnoughMoney()  | Test the inventory after a successful purchase     | 7 |
| 18  | testPurchaseBeverageInventoryWithNotEnoughMoney()  | Test the inventory after an unsuccessful purchase      | 7 |
| 19  | testPurchaseBeverageWithNullRecipe()  | Test purchasing a beverage with recipe that is null     | 7 |
| 20  | testPurchaseBeverageWithNotEnoughIngredient()  | Test purchasing a beverage with not enough ingredient    | 7 |

## Inventory Class's Test Cases: 
| ID | Name | Description | Requirement ID |
| :---| :---  | :--- | :--: |
| 21  | testSetChocolate()  | Test setting a chocolate with positive and negative number    |  |
| 22  | testAddChocolateWithString()  | Test add chocolate with a string value   |  |
| 23  | testAddChocolateWithNegativeNumber()  | Test add chocolate with a negative number as a value   |  |
| 24  | testSetCoffee()  | Test setting a coffee with positive and negative number   |  |
| 25  | testAddCoffeeWithString()  | Test add coffee with a string value   |  |
| 26  | testSetMilk()  | Test setting a coffee with positive and negative number    |  |
| 27  | testAddMilkWithString()  | Test add milk with a string value    |  |
| 28  | testSetSugar()  | Test setting a sugar with positive and negative number    |  |
| 29  | testAddSugarWithString()  | Test add sugar with a string value    |  |
| 30  | testEnoughIngredientsWithNotEnoughCoffee()  | Test the enoughIngredient() method when there is not enough coffee    |  |
| 31  | testEnoughIngredientsWithNotEnoughMilk()  | Test the enoughIngredient() method when there is not enough milk    |  |
| 32  | testEnoughIngredientsWithNotEnoughSugar()  | Test the enoughIngredient() method when there is not enough sugar    |  |
| 33  | testEnoughIngredientsWithNotEnoughChocolate()  | Test the enoughIngredient() method when there is not enough chocolate    |  |

## CoffeeMaker Class's Mock and Stub Test Cases:
| ID | Name | Description | Requirement ID |
| :---| :---  | :--- | :--: |
| 34  | testMockPurchaseBeverageWithEnoughMoneyEnoughIngredient()  | Test purchasing a beverage with enough money and enough ingredient using mock recipebook  | 7 |
| 35  | testMockPurchaseBeverageWithNotEnoughMoneyEnoughIngredient()  | Test purchasing a beverage with not enough money and enough ingredient using mock recipebook   | 7 |
| 36  | testMockPurchaseBeverageWithEnoughMoneyNotEnoughIngredient()  | Test purchasing a beverage with enough money and not enough ingredient using mock recipebook   | 7 |
| 37  | testMockPurchaseBeverageWithNotEnoughMoneyNotEnoughIngredient()  | Test purchasing a beverage with not enough money and not enough ingredient using mock recipebook  | 7 |
| 38  | testMockPurchaseBeverageWithNullRecipe()  | Test purchasing a beverage with recipe that is null using mock recipebook  | 7 |
| 39  | testMockPurchaseBeverageInventoryWithEnoughMoney()  | Test the inventory after a successful purchase using mock recipebook  | 7 |
| 40  | testMockPurchaseBeverageInventoryWithNotEnoughMoney()  | Test the inventory after an unsuccessful purchase using mock recipebook   | 7 |