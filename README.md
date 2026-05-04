# Restaurent-managment
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Order {
    char hotelName[50];
    char itemName[50];
    float price;
    int quantity;
    float total;
    struct Order *next;
};

struct Order *head = NULL;

char *restaurants[] = {
    "Chinese",
    "Thai",
    "South Indian",
    "North Indian",
    "Arabian"
};

char *menu[5][5] = {
    {"Fried Rice", "Hakka Noodles", "Gobi Manchurian", "Hot & Sour Soup", "Spring Rolls"},
    {"Pad Thai", "Green Curry", "Tom Yum Soup", "Thai Fried Rice", "Red Curry"},
    {"Masala Dosa", "Idli Sambar", "Vada Sambar", "Uttapam", "Filter Coffee"},
    {"Butter Chicken", "Paneer Butter Masala", "Naan", "Dal Makhani", "Chicken Tikka"},
    {"Chicken Shawarma", "Mandi Rice", "Grilled Chicken", "Falafel", "Hummus"}
};

float prices[5][5] = {
    {120, 130, 150, 100, 110},
    {200, 220, 180, 190, 230},
    {80, 50, 60, 90, 40},
    {250, 200, 40, 180, 220},
    {150, 300, 280, 120, 100}
};

struct Order* createNode(char hotel[], char item[], float price, int qty) {
    struct Order *newNode = (struct Order*)malloc(sizeof(struct Order));

    if (newNode == NULL) {
        printf("Memory allocation failed!\n");
        exit(1);
    }

    strcpy(newNode->hotelName, hotel);
    strcpy(newNode->itemName, item);
    newNode->price = price;
    newNode->quantity = qty;
    newNode->total = price * qty;
    newNode->next = NULL;

    return newNode;
}

void addOrder(char hotel[], char item[], float price, int qty) {
    struct Order *newNode = createNode(hotel, item, price, qty);

    if (head == NULL) {
        head = newNode;
    } else {
        struct Order *temp = head;
        while (temp->next != NULL)
            temp = temp->next;
        temp->next = newNode;
    }
}

float displayOrders() {
    if (head == NULL) {
        printf("No orders available!\n");
        return 0;
    }

    struct Order *temp = head;
    float subtotal = 0;

    printf("\n===== ORDER DETAILS =====\n");

    while (temp != NULL) {
        printf("%s | %s | Rs. %.2f | Qty: %d | Total: %.2f\n",
               temp->hotelName, temp->itemName,
               temp->price, temp->quantity, temp->total);

        subtotal += temp->total;
        temp = temp->next;
    }

    return subtotal;
}

void saveToFile(float total) {
    FILE *fp = fopen("bill.txt", "a");

    if (fp == NULL) {
        printf("Error opening file!\n");
        return;
    }

    fprintf(fp, "\n===== BILL =====\n");

    struct Order *temp = head;
    while (temp != NULL) {
        fprintf(fp, "%s | %s | %.2f | %d | %.2f\n",
                temp->hotelName, temp->itemName,
                temp->price, temp->quantity, temp->total);
        temp = temp->next;
    }

    fprintf(fp, "Grand Total: %.2f\n", total);
    fprintf(fp, "========================\n");

    fclose(fp);
}

// Clear memory
void clearOrders() {
    struct Order *temp;
    while (head != NULL) {
        temp = head;
        head = head->next;
        free(temp);
    }
}

// Show menu
void showMenu(int r) {
    printf("\n--- %s MENU ---\n", restaurants[r]);
    for (int i = 0; i < 5; i++) {
        printf("%d. %s - Rs. %.2f\n", i + 1, menu[r][i], prices[r][i]);
    }
}

// ---------------- MAIN ----------------
int main() {
    int choice, rChoice, itemChoice, qty;

    printf("====== RESTAURANT MANAGEMENT SYSTEM ======\n");

    do {
        printf("\n1. Add Order\n2. Generate Bill\n3. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);

        switch (choice) {

            case 1:
                printf("\nSelect Cuisine:\n");
                for (int i = 0; i < 5; i++) {
                    printf("%d. %s\n", i + 1, restaurants[i]);
                }

                printf("Enter choice: ");
                scanf("%d", &rChoice);

                if (rChoice < 1 || rChoice > 5) {
                    printf("Invalid choice!\n");
                    break;
                }

                rChoice--;

                showMenu(rChoice);

                printf("Select Item: ");
                scanf("%d", &itemChoice);

                if (itemChoice < 1 || itemChoice > 5) {
                    printf("Invalid item!\n");
                    break;
                }

                printf("Enter Quantity: ");
                scanf("%d", &qty);

                addOrder(
                    restaurants[rChoice],
                    menu[rChoice][itemChoice - 1],
                    prices[rChoice][itemChoice - 1],
                    qty
                );

                printf("Item added successfully!\n");
                break;

            case 2: {
                float total = displayOrders();
                printf("\nGrand Total: Rs. %.2f\n", total);

                saveToFile(total);
                printf("Bill saved to file.\n");

                clearOrders();
                break;
            }

            case 3:
                printf("Exiting...\n");
                break;

            default:
                printf("Invalid choice!\n");
        }

    } while (choice != 3);

    return 0;
}
