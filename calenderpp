#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define DATAFILE "events.dat"
#define TITLE_LEN 100
#define DESC_LEN 256

typedef struct {
    int day, month, year;
    int hour, minute;
    int duration_minutes;
    char title[TITLE_LEN];
    char description[DESC_LEN];
} Event;

typedef struct {
    Event *arr;
    size_t n;
} EventList;

/* ---------- Utilities ---------- */
int is_leap(int y) {
    return (y % 4 == 0 && y % 100 != 0) || (y % 400 == 0);
}

int days_in_month(int m, int y) {
    if (m==1 || m==3 || m==5 || m==7 || m==8 || m==10 || m==12) return 31;
    if (m==4 || m==6 || m==9 || m==11) return 30;
    return is_leap(y) ? 29 : 28;
}

int validate_date(int d, int m, int y, int h, int min) {
    if (y < 1900 || y > 3000) return 0;
    if (m < 1 || m > 12) return 0;
    if (d < 1 || d > days_in_month(m,y)) return 0;
    if (h < 0 || h > 23) return 0;
    if (min < 0 || min > 59) return 0;
    return 1;
}

long long event_timestamp(const Event *e) {
    struct tm tm = {0};
    tm.tm_mday = e->day;
    tm.tm_mon = e->month - 1;
    tm.tm_year = e->year - 1900;
    tm.tm_hour = e->hour;
    tm.tm_min = e->minute;
    return (long long)mktime(&tm);
}

int compare_events(const void *a, const void *b) {
    const Event *ea = (const Event *)a;
    const Event *eb = (const Event *)b;

    long long ta = event_timestamp(ea);
    long long tb = event_timestamp(eb);

    if (ta < tb) return -1;
    if (ta > tb) return 1;

    return strcmp(ea->title, eb->title);
}

/* ---------- EventList management ---------- */
void init_list(EventList *L) {
    L->arr = NULL;
    L->n = 0;
}
void free_list(EventList *L) {
    free(L->arr);
    L->arr = NULL;
    L->n = 0;
}

int find_conflict(EventList *L, const Event *e, int exclude_index) {
    long long t = event_timestamp(e);
    for (size_t i = 0; i < L->n; ++i) {
        if ((int)i == exclude_index) continue;
        if (event_timestamp(&L->arr[i]) == t)
            return (int)i + 1;
    }
    return 0;
}

void sort_list(EventList *L) {
    if (L->n > 1)
        qsort(L->arr, L->n, sizeof(Event), compare_events);
}

/* ---------- File I/O ---------- */
int load_events(EventList *L) {
    FILE *f = fopen(DATAFILE, "rb");
    if (!f) return 0;

    fseek(f, 0, SEEK_END);
    long sz = ftell(f);
    rewind(f);

    size_t count = sz / sizeof(Event);
    if (count == 0) { fclose(f); return 0; }

    L->arr = malloc(count * sizeof(Event));
    if (!L->arr) { fclose(f); return 0; }

    size_t read = fread(L->arr, sizeof(Event), count, f);
    fclose(f);

    L->n = read;
    sort_list(L);
    return (int)read;
}

int save_events(EventList *L) {
    FILE *f = fopen(DATAFILE, "wb");
    if (!f) {
        perror("Error opening data file");
        return 0;
    }
    if (L->n > 0)
        fwrite(L->arr, sizeof(Event), L->n, f);
    fclose(f);
    return 1;
}

/* ---------- CRUD operations ---------- */
void flush_input() {
    int c;
    while ((c = getchar()) != '\n' && c != EOF);
}

void add_event(EventList *L) {
    Event e;

    printf("Enter Title: ");
    flush_input();
    fgets(e.title, TITLE_LEN, stdin);
    e.title[strcspn(e.title, "\n")] = '\0';

    printf("Enter Description: ");
    fgets(e.description, DESC_LEN, stdin);
    e.description[strcspn(e.description, "\n")] = '\0';

    printf("Enter Date (DD MM YYYY): ");
    if (scanf("%d %d %d", &e.day, &e.month, &e.year) != 3) {
        printf("Invalid input.\n");
        return;
    }

    printf("Enter Start Time (HH MM): ");
    if (scanf("%d %d", &e.hour, &e.minute) != 2) {
        printf("Invalid input.\n");
        return;
    }

    printf("Enter Duration (minutes, 0 for default 60): ");
    if (scanf("%d", &e.duration_minutes) != 1)
        e.duration_minutes = 60;
    if (e.duration_minutes <= 0)
        e.duration_minutes = 60;

    if (!validate_date(e.day, e.month, e.year, e.hour, e.minute)) {
        printf("Invalid date/time.\n");
        return;
    }

    if (find_conflict(L, &e, -1)) {
        printf("Conflict: event already exists at same time.\n");
        return;
    }

    Event *tmp = realloc(L->arr, (L->n + 1) * sizeof(Event));
    if (!tmp) {
        printf("Memory error.\n");
        return;
    }

    L->arr = tmp;
    L->arr[L->n] = e;
    L->n++;

    sort_list(L);
    save_events(L);

    printf("Event added successfully.\n");
}

void print_event_brief(const Event *e, int idx) {
    printf("[%02d] %02d/%02d/%04d %02d:%02d - %s\n",
           idx,
           e->day, e->month, e->year, e->hour, e->minute, e->title);
}

void list_all_events(EventList *L) {
    if (L->n == 0) {
        printf("No events.\n");
        return;
    }

    printf("All Events:\n");
    for (size_t i = 0; i < L->n; i++)
        print_event_brief(&L->arr[i], (int)i + 1);
}

int choose_index(EventList *L, const char *prompt) {
    list_all_events(L);
    if (L->n == 0) return -1;

    printf("%s: ", prompt);
    int k;
    if (scanf("%d", &k) != 1) return -1;

    if (k < 1 || k > (int)L->n) {
        printf("Invalid.\n");
        return -1;
    }
    return k - 1;
}

void delete_event(EventList *L) {
    if (L->n == 0) {
        printf("No events.\n");
        return;
    }

    int idx = choose_index(L, "Select event number");
    if (idx < 0) return;

    for (size_t i = idx; i + 1 < L->n; i++)
        L->arr[i] = L->arr[i+1];

    L->n--;

    if (L->n == 0) {
        free(L->arr);
        L->arr = NULL;
    } else {
        Event *tmp = realloc(L->arr, L->n * sizeof(Event));
        if (tmp) L->arr = tmp;
    }

    save_events(L);
    printf("Event deleted.\n");
}

void view_event_details(EventList *L) {
    if (L->n == 0) { printf("No events.\n"); return; }

    int idx = choose_index(L, "Enter event number");
    if (idx < 0) return;

    Event *e = &L->arr[idx];
    printf("=== Event Details ===\n");
    printf("Title: %s\n", e->title);
    printf("Description: %s\n", e->description[0] ? e->description : "(none)");
    printf("Date: %02d/%02d/%04d\n", e->day, e->month, e->year);
    printf("Start: %02d:%02d\n", e->hour, e->minute);
    printf("Duration: %d minutes\n", e->duration_minutes);
}

void list_events_on_date(EventList *L) {
    int d, m, y;
    printf("Enter date (DD MM YYYY): ");
    if (scanf("%d %d %d", &d, &m, &y) != 3) return;

    int found = 0;

    for (size_t i = 0; i < L->n; i++) {
        if (L->arr[i].day == d && L->arr[i].month == m && L->arr[i].year == y) {
            print_event_brief(&L->arr[i], (int)i+1);
            found = 1;
        }
    }

    if (!found)
        printf("No events on this date.\n");
}

void display_month(EventList *L) {
    int month, year;
    printf("Enter month/year (MM YYYY): ");
    if (scanf("%d %d", &month, &year) != 2) return;

    int found = 0;

    for (size_t i = 0; i < L->n; i++) {
        if (L->arr[i].month == month && L->arr[i].year == year) {
            print_event_brief(&L->arr[i], (int)i+1);
            found = 1;
        }
    }

    if (!found)
        printf("No events in this month.\n");
}

void seed_demo(EventList *L) {
    if (L->n > 0) return;

    Event e1 = {12,4,2025,10,0,60,"Faculty Meeting","Monthly faculty meeting"};
    Event e2 = {18,4,2025,14,0,90,"Project Review","Project review"};
    Event e3 = {25,4,2025,9,30,120,"GIS Workshop","Workshop"};

    L->arr = malloc(3 * sizeof(Event));
    L->arr[0] = e1;
    L->arr[1] = e2;
    L->arr[2] = e3;
    L->n = 3;

    sort_list(L);
    save_events(L);
}

void print_menu() {
    printf("\n---- Department Calendar ----\n");
    printf("1. Add Event\n");
    printf("2. Delete Event\n");
    printf("3. List All Events\n");
    printf("4. View Event Details\n");
    printf("5. List Events on Date\n");
    printf("6. Display Events for Month\n");
    printf("7. Seed Demo Events\n");
    printf("8. Exit\n");
    printf("Enter your choice: ");
}

int main()
{
    EventList L;
    init_list(&L);
    load_events(&L);

    int choice;

    while (1) {
        print_menu();

        if (scanf("%d", &choice) != 1)
            break;

        switch (choice) {
            case 1: add_event(&L); break;
            case 2: delete_event(&L); break;
            case 3: list_all_events(&L); break;
            case 4: view_event_details(&L); break;
            case 5: list_events_on_date(&L); break;
           
            case 6: display_month(&L); break;
            case 7: seed_demo(&L); break;
            case 8: free_list(&L); printf("Goodbye.\n"); exit(0);
            default: printf("Invalid choice.\n");
        }
    }

    free_list(&L);
    return 0;
}
