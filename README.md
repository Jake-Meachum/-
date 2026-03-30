#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <conio.h>
#include <windows.h>
#include <time.h>

#define MAX_PRODUCTS 100
#define MAX_SALES 200
#define MAX_USERS 10
#define ADMIN_PASSWORD "admin123"

// 商品结构体
typedef struct {
    int id;                 // 商品编号
    char name[50];          // 商品名称
    char category[30];      // 商品类别
    float purchasePrice;    // 进货价
    float salePrice;        // 销售价
    int stock;              // 库存数量
    int minStock;           // 最低库存警戒线
    char supplier[50];      // 供应商
    char addTime[20];       // 添加时间
} Product;

// 销售记录结构体
typedef struct {
    int saleId;             // 销售单号
    int productId;          // 商品编号
    char productName[50];   // 商品名称
    int quantity;           // 销售数量
    float unitPrice;        // 单价
    float totalPrice;       // 总价
    char saleTime[20];      // 销售时间
    char cashier[20];       // 收银员
} SaleRecord;

// 用户结构体
typedef struct {
    char username[20];
    char password[20];
    int isAdmin;            // 1=管理员, 0=收银员
} User;

// 全局变量
Product products[MAX_PRODUCTS];
SaleRecord sales[MAX_SALES];
User users[MAX_USERS];
int productCount = 0;
int saleCount = 0;
int userCount = 0;
char currentUser[20] = "admin";
int isAdmin = 1;

// 函数声明
void initSystem();
void showMainMenu();
void showAdminMenu();
void showCashierMenu();
void addProduct();
void deleteProduct();
void modifyProduct();
void queryProduct();
void displayAllProducts();
void inventoryWarning();
void sellProduct();
void saleHistory();
void dailyReport();
void addUser();
void modifyPassword();
void saveData();
void loadData();
void sortProducts();
void searchByCategory();
void statistics();
void gotoxy(int x, int y);
void drawBox(int x, int y, int width, int height);
void setColor(int color);
void clearScreen();

// 工具函数
void gotoxy(int x, int y) {
    COORD coord;
    coord.X = x;
    coord.Y = y;
    SetConsoleCursorPosition(GetStdHandle(STD_OUTPUT_HANDLE), coord);
}

void setColor(int color) {
    SetConsoleTextAttribute(GetStdHandle(STD_OUTPUT_HANDLE), color);
}

void drawBox(int x, int y, int width, int height) {
    int i;
    gotoxy(x, y);
    printf("╔");
    for (i = 0; i < width - 2; i++) printf("═");
    printf("╗");

    for (i = 1; i < height - 1; i++) {
        gotoxy(x, y + i);
        printf("║");
        gotoxy(x + width - 1, y + i);
        printf("║");
    }

    gotoxy(x, y + height - 1);
    printf("╚");
    for (i = 0; i < width - 2; i++) printf("═");
    printf("╝");
}

void clearScreen() {
    system("cls");
}

void getCurrentTime(char* buffer) {
    time_t now;
    struct tm* tm_info;
    time(&now);
    tm_info = localtime(&now);
    strftime(buffer, 20, "%Y-%m-%d %H:%M", tm_info);
}

// 初始化系统
void initSystem() {
    // 添加默认管理员
    strcpy(users[0].username, "admin");
    strcpy(users[0].password, ADMIN_PASSWORD);
    users[0].isAdmin = 1;
    userCount = 1;

    // 添加一些示例商品
    Product p1 = { 1001, "可口可乐", "饮料", 2.0, 3.5, 100, 20, "可口可乐公司", "" };
    Product p2 = { 1002, "乐事薯片", "零食", 4.0, 6.5, 80, 15, "百事食品", "" };
    Product p3 = { 1003, "康师傅方便面", "速食", 2.5, 4.0, 150, 30, "康师傅集团", "" };
    Product p4 = { 1004, "蒙牛纯牛奶", "乳制品", 3.0, 5.0, 60, 10, "蒙牛乳业", "" };
    Product p5 = { 1005, "奥利奥饼干", "零食", 5.0, 8.0, 50, 10, "亿滋食品", "" };

    getCurrentTime(p1.addTime);
    getCurrentTime(p2.addTime);
    getCurrentTime(p3.addTime);
    getCurrentTime(p4.addTime);
    getCurrentTime(p5.addTime);

    products[0] = p1;
    products[1] = p2;
    products[2] = p3;
    products[3] = p4;
    products[4] = p5;
    productCount = 5;

    loadData();
}

// 登录验证
int login() {
    char username[20],  password[20];
    int i;

    clearScreen();
    setColor(11);
    drawBox(20, 5, 40, 12);
    gotoxy(30, 7);
    setColor(14);
    printf("超 市 管 理 系 统");
    gotoxy(25, 9);
    setColor(15);
    printf("用户名: ");
    gotoxy(25, 11);
    printf("密  码: ");

    gotoxy(33, 9);
    scanf("%s", username);
    gotoxy(33, 11);

    // 密码输入隐藏
    i = 0;
    char ch;
    while ((ch = _getch()) != '\r') {
        if (ch == '\b' && i > 0) {
            i--;
            printf("\b \b");
        }
        else if (ch != '\b') {
            password[i++] = ch;
            printf("*");
        }
    }
    password[i] = '\0';

    for (i = 0; i < userCount; i++) {
        if (strcmp(users[i].username, username) == 0 &&
            strcmp(users[i].password, password) == 0) {
            strcpy(currentUser, username);
            isAdmin = users[i].isAdmin;
            return 1;
        }
    }
    return 0;
}

// 显示主菜单
void showMainMenu() {
    int choice;

    while (1) {
        clearScreen();
        setColor(11);
        drawBox(15, 3, 50, 20);

        gotoxy(28, 5);
        setColor(14);
        printf("超 市 管 理 系 统");
        gotoxy(20, 6);
        setColor(8);
        printf("当前用户: %s [%s]", currentUser, isAdmin ? "管理员" : "收银员");

        setColor(15);
        gotoxy(25, 8);  printf("1. 商品管理");
        gotoxy(25, 10); printf("2. 销售管理");
        gotoxy(25, 12); printf("3. 库存管理");
        gotoxy(25, 14); printf("4. 报表统计");
        gotoxy(25, 16); printf("5. 系统设置");
        gotoxy(25, 18); printf("0. 退出系统");

        gotoxy(25, 20);
        printf("请选择: ");
        scanf("%d", &choice);

        switch (choice) {
        case 1: showAdminMenu(); break;
        case 2: showCashierMenu(); break;
        case 3: inventoryWarning(); break;
        case 4: statistics(); break;
        case 5:
            if (isAdmin) {
                int subChoice;
                clearScreen();
                printf("\n  1. 添加用户\n  2. 修改密码\n  0. 返回\n  选择: ");
                scanf("%d", &subChoice);
                if (subChoice == 1) addUser();
                else if (subChoice == 2) modifyPassword();
            }
            else {
                printf("\n  权限不足！");
                getch();
            }
            break;
        case 0:
            saveData();
            printf("\n  感谢使用，再见！\n");
            exit(0);
        default:
            printf("\n  无效选择！");
            getch();
        }
    }
}

// 管理员菜单 - 商品管理
void showAdminMenu() {
    int choice;

    while (1) {
        clearScreen();
        setColor(11);
        drawBox(15, 3, 50, 18);

        gotoxy(28, 5);
        setColor(14);
        printf("商 品 管 理");

        setColor(15);
        gotoxy(25, 7);  printf("1. 添加商品");
        gotoxy(25, 9);  printf("2. 删除商品");
        gotoxy(25, 11); printf("3. 修改商品");
        gotoxy(25, 13); printf("4. 查询商品");
        gotoxy(25, 15); printf("5. 显示所有商品");
        gotoxy(25, 17); printf("0. 返回主菜单");

        gotoxy(25, 19);
        printf("请选择: ");
        scanf("%d", &choice);

        switch (choice) {
        case 1: addProduct(); break;
        case 2: deleteProduct(); break;
        case 3: modifyProduct(); break;
        case 4: queryProduct(); break;
        case 5: displayAllProducts(); break;
        case 0: return;
        default:
            printf("\n  无效选择！");
            getch();
        }
    }
}

// 收银员菜单 - 销售管理
void showCashierMenu() {
    int choice;

    while (1) {
        clearScreen();
        setColor(11);
        drawBox(15, 3, 50, 16);

        gotoxy(28, 5);
        setColor(14);
        printf("销 售 管 理");

        setColor(15);
        gotoxy(25, 7);  printf("1. 商品销售");
        gotoxy(25, 9);  printf("2. 销售记录查询");
        gotoxy(25, 11); printf("3. 当日销售报表");
        gotoxy(25, 13); printf("4. 库存预警查询");
        gotoxy(25, 15); printf("0. 返回主菜单");

        gotoxy(25, 17);
        printf("请选择: ");
        scanf("%d", &choice);

        switch (choice) {
        case 1: sellProduct(); break;
        case 2: saleHistory(); break;
        case 3: dailyReport(); break;
        case 4: inventoryWarning(); break;
        case 0: return;
        default:
            printf("\n  无效选择！");
            getch();
        }
    }
}

// 添加商品
void addProduct() {
    Product p;
    clearScreen();
    setColor(14);
    printf("\n  ========== 添加商品 ==========\n\n");
    setColor(15);

    printf("  商品编号: ");
    scanf("%d", &p.id);

    // 检查编号是否重复
    for (int i = 0; i < productCount; i++) {
        if (products[i].id == p.id) {
            printf("\n  错误：该编号已存在！\n");
            getch();
            return;
        }
    }

    printf("  商品名称: ");
    scanf("%s", p.name);
    printf("  商品类别: ");
    scanf("%s", p.category);
    printf("  进货价格: ");
    scanf("%f", &p.purchasePrice);
    printf("  销售价格: ");
    scanf("%f", &p.salePrice);
    printf("  初始库存: ");
    scanf("%d", &p.stock);
    printf("  最低库存警戒线: ");
    scanf("%d", &p.minStock);
    printf("  供应商: ");
    scanf("%s", p.supplier);

    getCurrentTime(p.addTime);

    products[productCount++] = p;

    printf("\n  商品添加成功！\n");
    getch();
}

// 删除商品
void deleteProduct() {
    int id, i, found = 0;
    clearScreen();
    printf("\n  ========== 删除商品 ==========\n\n");
    printf("  请输入要删除的商品编号: ");
    scanf("%d", &id);

    for (i = 0; i < productCount; i++) {
        if (products[i].id == id) {
            found = 1;
            printf("\n  找到商品: %s (库存: %d)\n", products[i].name, products[i].stock);
            printf("  确认删除？(1=是, 0=否): ");
            int confirm;
            scanf("%d", &confirm);
            if (confirm == 1) {
                // 移动数组元素
                for (int j = i; j < productCount - 1; j++) {
                    products[j] = products[j + 1];
                }
                productCount--;
                printf("  删除成功！\n");
            }
            else {
                printf("  已取消删除。\n");
            }
            break;
        }
    }

    if (!found) printf("\n  未找到该编号的商品！\n");
    getch();
}

// 修改商品
void modifyProduct() {
    int id, i, found = 0;
    clearScreen();
    printf("\n  ========== 修改商品 ==========\n\n");
    printf("  请输入要修改的商品编号: ");
    scanf("%d", &id);

    for (i = 0; i < productCount; i++) {
        if (products[i].id == id) {
            found = 1;
            printf("\n  当前信息:\n");
            printf("  名称: %s\n", products[i].name);
            printf("  类别: %s\n", products[i].category);
            printf("  进货价: %.2f\n", products[i].purchasePrice);
            printf("  销售价: %.2f\n", products[i].salePrice);
            printf("  库存: %d\n", products[i].stock);
            printf("  最低库存: %d\n", products[i].minStock);

            printf("\n  请输入新信息(直接回车保持不变):\n");

            char input[50];
            printf("  新名称[%s]: ", products[i].name);
            scanf("%s", input);
            if (strlen(input) > 0) strcpy(products[i].name, input);

            printf("  新销售价[%.2f]: ", products[i].salePrice);
            float newPrice;
            if (scanf("%f", &newPrice) == 1) products[i].salePrice = newPrice;

            printf("  新增库存[0]: ");
            int addStock;
            if (scanf("%d", &addStock) == 1) products[i].stock += addStock;

            printf("  修改成功！\n");
            break;
        }
    }

    if (!found) printf("\n  未找到该编号的商品！\n");
    getch();
}

// 查询商品
void queryProduct() {
    int choice, id;
    char name[50], category[30];

    clearScreen();
    printf("\n  ========== 查询商品 ==========\n\n");
    printf("  1. 按编号查询\n");
    printf("  2. 按名称查询\n");
    printf("  3. 按类别查询\n");
    printf("  选择: ");
    scanf("%d", &choice);

    int found = 0;
    switch (choice) {
    case 1:
        printf("  输入商品编号: ");
        scanf("%d", &id);
        for (int i = 0; i < productCount; i++) {
            if (products[i].id == id) {
                printf("\n  编号: %d\n", products[i].id);
                printf("  名称: %s\n", products[i].name);
                printf("  类别: %s\n", products[i].category);
                printf("  销售价: %.2f元\n", products[i].salePrice);
                printf("  库存: %d\n", products[i].stock);
                found = 1;
                break;
            }
        }
        break;
    case 2:
        printf("  输入商品名称: ");
        scanf("%s", name);
        printf("\n  查询结果:\n");
        printf("  %-8s %-15s %-10s %-8s %-8s\n", "编号", "名称", "类别", "售价", "库存");
        for (int i = 0; i < productCount; i++) {
            if (strstr(products[i].name, name) != NULL) {
                printf("  %-8d %-15s %-10s %-8.2f %-8d\n",
                    products[i].id, products[i].name, products[i].category,
                    products[i].salePrice, products[i].stock);
                found = 1;
            }
        }
        break;
    case 3:
        printf("  输入商品类别: ");
        scanf("%s", category);
        printf("\n  类别 [%s] 的商品:\n", category);
        printf("  %-8s %-15s %-8s %-8s\n", "编号", "名称", "售价", "库存");
        for (int i = 0; i < productCount; i++) {
            if (strcmp(products[i].category, category) == 0) {
                printf("  %-8d %-15s %-8.2f %-8d\n",
                    products[i].id, products[i].name,
                    products[i].salePrice, products[i].stock);
                found = 1;
            }
        }
        break;
    }

    if (!found) printf("  未找到匹配的商品！\n");
    getch();
}

// 显示所有商品
void displayAllProducts() {
    clearScreen();
    printf("\n  ==================== 商品列表 ====================\n\n");
    printf("  %-6s %-15s %-10s %-8s %-8s %-10s\n",
        "编号", "名称", "类别", "进货价", "销售价", "库存");
    printf("  --------------------------------------------------------\n");

    for (int i = 0; i < productCount; i++) {
        printf("  %-6d %-15s %-10s %-8.2f %-8.2f %-10d %s\n",
            products[i].id,
            products[i].name,
            products[i].category,
            products[i].purchasePrice,
            products[i].salePrice,
            products[i].stock,
            products[i].stock < products[i].minStock ? "[库存不足]" : "");
    }

    printf("\n  共 %d 种商品\n", productCount);
    printf("  按任意键返回...");
    getch();
}

// 库存预警
void inventoryWarning() {
    clearScreen();
    printf("\n  ==================== 库存预警 ====================\n\n");
    printf("  %-6s %-15s %-8s %-10s %-10s\n",
        "编号", "名称", "当前库存", "最低库存", "状态");
    printf("  ------------------------------------------------\n");

    int warningCount = 0;
    for (int i = 0; i < productCount; i++) {
        if (products[i].stock <= products[i].minStock) {
            printf("  %-6d %-15s %-8d %-10d %-10s\n",
                products[i].id,
                products[i].name,
                products[i].stock,
                products[i].minStock,
                products[i].stock == 0 ? "缺货" : "库存不足");
            warningCount++;
        }
    }

    if (warningCount == 0) {
        printf("  所有商品库存充足！\n");
    }
    else {
        printf("\n  警告：有 %d 种商品需要补货！\n", warningCount);
    }
    getch();
}

// 商品销售
void sellProduct() {
    int id, quantity, i;
    float total = 0;
    char continueSale = 'y';

    clearScreen();
    printf("\n  ==================== 收银台 ====================\n\n");

    while (continueSale == 'y' || continueSale == 'Y') {
        printf("  请输入商品编号: ");
        scanf("%d", &id);

        int found = 0;
        for (i = 0; i < productCount; i++) {
            if (products[i].id == id) {
                found = 1;
                printf("  商品: %s  单价: %.2f元  库存: %d\n",
                    products[i].name, products[i].salePrice, products[i].stock);
                printf("  请输入数量: ");
                scanf("%d", &quantity);

                if (quantity > products[i].stock) {
                    printf("  错误：库存不足！\n");
                    break;
                }

                float subtotal = products[i].salePrice * quantity;
                total += subtotal;

                // 减少库存
                products[i].stock -= quantity;

                // 记录销售
                SaleRecord s;
                s.saleId = saleCount + 1;
                s.productId = id;
                strcpy(s.productName, products[i].name);
                s.quantity = quantity;
                s.unitPrice = products[i].salePrice;
                s.totalPrice = subtotal;
                getCurrentTime(s.saleTime);
                strcpy(s.cashier, currentUser);

                sales[saleCount++] = s;

                printf("  小计: %.2f元\n", subtotal);
                break;
            }
        }

        if (!found) printf("  未找到该商品！\n");

        printf("\n  继续添加商品？(y/n): ");
        scanf(" %c", &continueSale);
    }

    printf("\n  ========================================\n");
    printf("  应收金额: %.2f元\n", total);

    float payment, change;
    printf("  实收金额: ");
    scanf("%f", &payment);
    change = payment - total;
    printf("  找零: %.2f元\n", change);
    printf("  ========================================\n");
    printf("  交易完成！\n");

    getch();
}

// 销售记录查询
void saleHistory() {
    clearScreen();
    printf("\n  ==================== 销售记录 ====================\n\n");
    printf("  %-6s %-6s %-15s %-6s %-8s %-10s %-10s\n",
        "单号", "商品号", "商品名", "数量", "总价", "时间", "收银员");
    printf("  -----------------------------------------------------------\n");

    for (int i = saleCount - 1; i >= 0 && i >= saleCount - 20; i--) {
        printf("  %-6d %-6d %-15s %-6d %-8.2f %-10s %-10s\n",
            sales[i].saleId,
            sales[i].productId,
            sales[i].productName,
            sales[i].quantity,
            sales[i].totalPrice,
            sales[i].saleTime,
            sales[i].cashier);
    }

    printf("\n  最近 %d 条记录 (共 %d 条)\n",
        saleCount > 20 ? 20 : saleCount, saleCount);
    getch();
}

// 当日销售报表
void dailyReport() {
    char today[11];
    getCurrentTime(today);
    today[10] = '\0'; // 只保留日期部分

    float totalSales = 0;
    int totalQuantity = 0;
    float totalProfit = 0;

    clearScreen();
    printf("\n  ==================== 当日销售报表 ====================\n");
    printf("  日期: %s\n\n", today);

    printf("  %-15s %-8s %-10s %-10s\n",
        "商品名称", "销量", "销售额", "利润");
    printf("  --------------------------------------------\n");

    for (int i = 0; i < saleCount; i++) {
        if (strncmp(sales[i].saleTime, today, 10) == 0) {
            // 查找对应商品的进货价
            float purchasePrice = 0;
            for (int j = 0; j < productCount; j++) {
                if (products[j].id == sales[i].productId) {
                    purchasePrice = products[j].purchasePrice;
                    break;
                }
            }

            float profit = (sales[i].unitPrice - purchasePrice) * sales[i].quantity;
            totalProfit += profit;
            totalSales += sales[i].totalPrice;
            totalQuantity += sales[i].quantity;

            printf("  %-15s %-8d %-10.2f %-10.2f\n",
                sales[i].productName,
                sales[i].quantity,
                sales[i].totalPrice,
                profit);
        }
    }

    printf("  --------------------------------------------\n");
    printf("  总销量: %d 件\n", totalQuantity);
    printf("  总销售额: %.2f 元\n", totalSales);
    printf("  总利润: %.2f 元\n", totalProfit);
    printf("  毛利率: %.2f%%\n", totalSales > 0 ? (totalProfit / totalSales) * 100 : 0);

    getch();
}

// 统计信息
void statistics() {
    clearScreen();
    printf("\n  ==================== 经营统计 ====================\n\n");

    // 计算各类别商品数量
    int categoryCount = 0;
    char categories[20][30];
    int catProductCount[20] = { 0 };
    float catSales[20] = { 0 };

    for (int i = 0; i < productCount; i++) {
        int found = 0;
        for (int j = 0; j < categoryCount; j++) {
            if (strcmp(categories[j], products[i].category) == 0) {
                catProductCount[j]++;
                found = 1;
                break;
            }
        }
        if (!found && categoryCount < 20) {
            strcpy(categories[categoryCount], products[i].category);
            catProductCount[categoryCount] = 1;
            categoryCount++;
        }
    }

    printf("  【商品统计】\n");
    printf("  商品种类总数: %d\n", productCount);
    printf("  类别分布:\n");
    for (int i = 0; i < categoryCount; i++) {
        printf("    - %s: %d 种商品\n", categories[i], catProductCount[i]);
    }

    // 库存总值
    float inventoryValue = 0;
    for (int i = 0; i < productCount; i++) {
        inventoryValue += products[i].purchasePrice * products[i].stock;
    }
    printf("\n  库存总值(成本): %.2f 元\n", inventoryValue);

    // 销售统计
    float totalSales = 0;
    for (int i = 0; i < saleCount; i++) {
        totalSales += sales[i].totalPrice;
    }
    printf("\n  【销售统计】\n");
    printf("  历史销售单数: %d\n", saleCount);
    printf("  历史总销售额: %.2f 元\n", totalSales);

    getch();
}

// 添加用户
void addUser() {
    if (userCount >= MAX_USERS) {
        printf("\n  用户数量已达上限！\n");
        getch();
        return;
    }

    clearScreen();
    printf("\n  ========== 添加用户 ==========\n\n");

    printf("  用户名: ");
    scanf("%s", users[userCount].username);
    printf("  密码: ");
    scanf("%s", users[userCount].password);
    printf("  权限(1=管理员, 0=收银员): ");
    scanf("%d", &users[userCount].isAdmin);

    userCount++;
    printf("\n  用户添加成功！\n");
    getch();
}

// 修改密码
void modifyPassword() {
    char oldPass[20], newPass[20];
    int i;

    clearScreen();
    printf("\n  ========== 修改密码 ==========\n\n");

    printf("  请输入原密码: ");
    scanf("%s", oldPass);

    for (i = 0; i < userCount; i++) {
        if (strcmp(users[i].username, currentUser) == 0) {
            if (strcmp(users[i].password, oldPass) != 0) {
                printf("  原密码错误！\n");
                getch();
                return;
            }
            printf("  请输入新密码: ");
            scanf("%s", newPass);
            strcpy(users[i].password, newPass);
            printf("  密码修改成功！\n");
            getch();
            return;
        }
    }
}

// 保存数据到文件
void saveData() {
    FILE* fp;

    // 保存商品数据
    fp = fopen("products.dat", "wb");
    if (fp != NULL) {
        fwrite(&productCount, sizeof(int), 1, fp);
        fwrite(products, sizeof(Product), productCount, fp);
        fclose(fp);
    }

    // 保存销售记录
    fp = fopen("sales.dat", "wb");
    if (fp != NULL) {
        fwrite(&saleCount, sizeof(int), 1, fp);
        fwrite(sales, sizeof(SaleRecord), saleCount, fp);
        fclose(fp);
    }

    // 保存用户数据
    fp = fopen("users.dat", "wb");
    if (fp != NULL) {
        fwrite(&userCount, sizeof(int), 1, fp);
        fwrite(users, sizeof(User), userCount, fp);
        fclose(fp);
    }
}

// 从文件加载数据
void loadData() {
    FILE* fp;

    // 加载商品数据
    fp = fopen("products.dat", "rb");
    if (fp != NULL) {
        fread(&productCount, sizeof(int), 1, fp);
        if (productCount > MAX_PRODUCTS) productCount = MAX_PRODUCTS;
        fread(products, sizeof(Product), productCount, fp);
        fclose(fp);
    }

    // 加载销售记录
    fp = fopen("sales.dat", "rb");
    if (fp != NULL) {
        fread(&saleCount, sizeof(int), 1, fp);
        if (saleCount > MAX_SALES) saleCount = MAX_SALES;
        fread(sales, sizeof(SaleRecord), saleCount, fp);
        fclose(fp);
    }

    // 加载用户数据
    fp = fopen("users.dat", "rb");
    if (fp != NULL) {
        fread(&userCount, sizeof(int), 1, fp);
        if (userCount > MAX_USERS) userCount = MAX_USERS;
        fread(users, sizeof(User), userCount, fp);
        fclose(fp);
    }
}

int main() {
    // 设置控制台编码为中文
    system("chcp 65001");
    system("cls");

    initSystem();

    // 登录验证
    int loginAttempts = 0;
    while (loginAttempts < 3) {
        if (login()) {
            showMainMenu();
            return 0;
        }
        else {
            printf("\n\n  用户名或密码错误！\n");
            loginAttempts++;
            if (loginAttempts < 3) {
                printf("  还剩 %d 次机会\n", 3 - loginAttempts);
            }
            getch();
        }
    }

    printf("\n  登录失败次数过多，程序退出。\n");
    return 1;
}
