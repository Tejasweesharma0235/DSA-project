# DSA-project
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX 100

// Structure for product
typedef struct Product {
    int id;
    char name[50];
    float price;
    int quantity;
} Product;

// BST Node
typedef struct Node {
    Product data;
    struct Node *left;
    struct Node *right;
} Node;

// Global array for binary search and heap sort
Product products[MAX];
int count = 0;

// Function to create a new BST node
Node* createNode(Product p) {
    Node *newNode = (Node*)malloc(sizeof(Node));

    if (newNode == NULL) {
        printf("Memory allocation failed!\n");
        exit(1);
    }

    newNode->data = p;
    newNode->left = NULL;
    newNode->right = NULL;

    return newNode;
}

// 1. BINARY SEARCH TREE

// Insert product into BST
Node* insert(Node *root, Product p) {
    if (root == NULL)
        return createNode(p);

    if (p.id < root->data.id)
        root->left = insert(root->left, p);

    else if (p.id > root->data.id)
        root->right = insert(root->right, p);

    else
        printf("Product ID already exists!\n");

    return root;
}

// Search product in BST
Node* searchBST(Node *root, int id) {
    if (root == NULL || root->data.id == id)
        return root;

    if (id < root->data.id)
        return searchBST(root->left, id);

    return searchBST(root->right, id);
}

// Find minimum node
Node* findMin(Node *root) {
    while (root != NULL && root->left != NULL)
        root = root->left;

    return root;
}

// Delete product from BST
Node* deleteProduct(Node *root, int id) {
    if (root == NULL)
        return NULL;

    if (id < root->data.id) {
        root->left = deleteProduct(root->left, id);
    }
    else if (id > root->data.id) {
        root->right = deleteProduct(root->right, id);
    }
    else {
        // Case 1: No left child
        if (root->left == NULL) {
            Node *temp = root->right;
            free(root);
            return temp;
        }

        // Case 2: No right child
        else if (root->right == NULL) {
            Node *temp = root->left;
            free(root);
            return temp;
        }

        // Case 3: Two children
        Node *temp = findMin(root->right);

        root->data = temp->data;

        root->right = deleteProduct(root->right,
                                    temp->data.id);
    }

    return root;
}

// Store BST products in array using inorder traversal
void inorderStore(Node *root) {
    if (root == NULL)
        return;

    inorderStore(root->left);

    if (count < MAX)
        products[count++] = root->data;

    inorderStore(root->right);
}

// Display product
void displayProduct(Product p) {
    printf("%-10d %-20s %-12.2f %-10d\n",
           p.id, p.name, p.price, p.quantity);
}

// Display all products
void displayAll(Node *root) {
    count = 0;
    inorderStore(root);

    if (count == 0) {
        printf("\nInventory is empty!\n");
        return;
    }

    printf("\nID        NAME                 PRICE        QUANTITY\n");
    printf("--------------------------------------------------------\n");

    for (int i = 0; i < count; i++)
        displayProduct(products[i]);
}

// 2. BINARY SEARCH

void binarySearchProduct(Node *root) {
    count = 0;
    inorderStore(root);

    if (count == 0) {
        printf("\nInventory is empty!\n");
        return;
    }

    int id;
    printf("Enter Product ID to search: ");
    scanf("%d", &id);

    int low = 0;
    int high = count - 1;
    int found = 0;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (products[mid].id == id) {
            printf("\nProduct Found!\n");
            printf("ID        NAME                 PRICE        QUANTITY\n");
            displayProduct(products[mid]);
            found = 1;
            break;
        }
        else if (products[mid].id < id)
            low = mid + 1;
        else
            high = mid - 1;
    }

    if (!found)
        printf("\nProduct not found!\n");
}

// 3. HEAP SORT

// Compare products according to selected ranking
int compare(Product a, Product b, int choice) {
    if (choice == 1)
        return a.price < b.price;

    if (choice == 2)
        return a.quantity < b.quantity;

    return 0;
}

// Swap two products
void swap(Product *a, Product *b) {
    Product temp = *a;
    *a = *b;
    *b = temp;
}

// Heapify function
void heapify(Product arr[], int n, int i, int choice) {
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;

    if (left < n && compare(arr[left], arr[largest], choice))
        largest = left;

    if (right < n && compare(arr[right], arr[largest], choice))
        largest = right;

    if (largest != i) {
        swap(&arr[i], &arr[largest]);
        heapify(arr, n, largest, choice);
    }
}

// Heap Sort function
void heapSort(Product arr[], int n, int choice) {

    // Build max heap
    for (int i = n / 2 - 1; i >= 0; i--)
        heapify(arr, n, i, choice);

    // Extract elements
    for (int i = n - 1; i > 0; i--) {
        swap(&arr[0], &arr[i]);
        heapify(arr, i, 0, choice);
    }
}

// Rank products
void rankProducts(Node *root) {
    count = 0;
    inorderStore(root);

    if (count == 0) {
        printf("\nInventory is empty!\n");
        return;
    }

    int choice;

    printf("\n1. Rank by Price (Low to High)\n");
    printf("2. Rank by Stock Quantity (Low to High)\n");
    printf("Enter your choice: ");
    scanf("%d", &choice);

    if (choice != 1 && choice != 2) {
        printf("Invalid choice!\n");
        return;
    }

    heapSort(products, count, choice);

    printf("\n========== PRODUCT RANKING ==========\n");

    if (choice == 1)
        printf("Ranking based on Price:\n");
    else
        printf("Ranking based on Stock Quantity:\n");

    printf("\nID        NAME                 PRICE        QUANTITY\n");
    printf("--------------------------------------------------------\n");

    for (int i = 0; i < count; i++)
        displayProduct(products[i]);
}

// Add product
void addProduct(Node **root) {
    Product p;

    if (count >= MAX) {
        printf("Maximum inventory capacity reached!\n");
        return;
    }

    printf("\nEnter Product ID: ");
    scanf("%d", &p.id);

    if (p.id <= 0) {
        printf("Product ID must be positive!\n");
        return;
    }

    if (searchBST(*root, p.id) != NULL) {
        printf("Product ID already exists!\n");
        return;
    }

    printf("Enter Product Name: ");
    scanf(" %49[^\n]", p.name);

    printf("Enter Product Price: ");
    scanf("%f", &p.price);

    printf("Enter Product Quantity: ");
    scanf("%d", &p.quantity);

    if (p.price < 0 || p.quantity < 0) {
        printf("Price and quantity cannot be negative!\n");
        return;
    }

    *root = insert(*root, p);

    printf("\nProduct added successfully!\n");
}

// Delete product
void removeProduct(Node **root) {
    int id;

    printf("\nEnter Product ID to delete: ");
    scanf("%d", &id);

    if (searchBST(*root, id) == NULL) {
        printf("Product not found!\n");
        return;
    }

    *root = deleteProduct(*root, id);

    printf("Product deleted successfully!\n");
}

// Update stock quantity
void updateStock(Node *root) {
    int id, quantity;

    printf("\nEnter Product ID: ");
    scanf("%d", &id);

    Node *temp = searchBST(root, id);

    if (temp == NULL) {
        printf("Product not found!\n");
        return;
    }

    printf("Current Quantity: %d\n", temp->data.quantity);

    printf("Enter New Quantity: ");
    scanf("%d", &quantity);

    if (quantity < 0) {
        printf("Quantity cannot be negative!\n");
        return;
    }

    temp->data.quantity = quantity;

    printf("Stock updated successfully!\n");
}

// Free allocated BST memory
void freeTree(Node *root) {
    if (root == NULL)
        return;

    freeTree(root->left);
    freeTree(root->right);
    free(root);
}

// Main function
int main() {

    Node *root = NULL;
    int choice;

    printf("\n========================================\n");
    printf("   INVENTORY PRODUCT LOOKUP SYSTEM\n");
    printf("========================================\n");

    do {
        printf("\n--------------- MAIN MENU ---------------\n");

        printf("1. Add Product\n");
        printf("2. Display All Products\n");
        printf("3. Search Product (BST)\n");
        printf("4. Search Product (Binary Search)\n");
        printf("5. Delete Product\n");
        printf("6. Rank Products using Heap Sort\n");
        printf("7. Update Stock Quantity\n");
        printf("8. Exit\n");

        printf("-----------------------------------------\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {

            case 1:
                addProduct(&root);
                break;

            case 2:
                displayAll(root);
                break;

            case 3: {
                int id;

                printf("Enter Product ID: ");
                scanf("%d", &id);

                Node *temp = searchBST(root, id);

                if (temp != NULL) {
                    printf("\nProduct Found!\n");
                    printf("ID        NAME                 PRICE        QUANTITY\n");
                    displayProduct(temp->data);
                }
                else {
                    printf("Product not found!\n");
                }
                break;
            }

            case 4:
                binarySearchProduct(root);
                break;

            case 5:
                removeProduct(&root);
                break;

            case 6:
                rankProducts(root);
                break;

            case 7:
                updateStock(root);
                break;

            case 8:
                printf("\nThank you for using Inventory System!\n");
                break;

            default:
                printf("Invalid choice! Try again.\n");
        }

    } while (choice != 8);

    freeTree(root);

    return 0;
}
