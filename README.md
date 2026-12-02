# Linked-list-C

#include <stdio.h>
#include <stdlib.h>

// Struktur Event
typedef struct Event
{
    int id;
    int data;
    struct Event* next;
} Event;

// Pointer untuk head dan tail queue
Event* head = NULL;
Event* tail = NULL;

// Fungsi menambahkan event ke belakang queue
void PushEvent(int id, int data)
{
    Event* newEvent = (Event*)malloc(sizeof(Event));

    // Periksa apakah malloc berhasil
    if (newEvent == NULL)
    {
        printf("Gagal mengalokasikan memori!\n");
        return;
    }

    newEvent->id = id;
    newEvent->data = data;
    newEvent->next = NULL;

    // Jika queue masih kosong
    if (head == NULL)
    {
        head = newEvent;
        tail = newEvent;
    }
    else
    {
        tail->next = newEvent;
        tail = newEvent;
    }
}

// Fungsi mengambil event dari depan queue
int PopEvent(Event* out)
{
    if (head == NULL || out == NULL)
    {
        return 0;
    }

    Event* temp = head;

    // Salin data event ke variabel out
    out->id = temp->id;
    out->data = temp->data;

    // Pindahkan head ke node berikutnya
    head = head->next;

    // Jika queue menjadi kosong
    if (head == NULL)
    {
        tail = NULL;
    }

    // Bebaskan memori node
    free(temp);

    return 1;
}

// Fungsi menghitung jumlah event
int GetEventCount(void)
{
    int count = 0;
    Event* current = head;

    while (current != NULL)
    {
        count++;
        current = current->next;
    }

    return count;
}

// Fungsi menghapus semua event
void ClearEvent(void)
{
    Event* current = head;

    while (current != NULL)
    {
        Event* temp = current;
        current = current->next;
        free(temp);
    }

    head = NULL;
    tail = NULL;
}

// Program utama untuk pengujian
int main(void)
{
    Event event;

    // Menambahkan event
    PushEvent(1, 100);
    PushEvent(2, 200);
    PushEvent(3, 300);

    printf("Jumlah event: %d\n", GetEventCount());

    // Mengambil event dari queue
    while (PopEvent(&event))
    {
        printf("Event ID: %d, Data: %d\n",
               event.id, event.data);
    }

    printf("Jumlah event setelah Pop: %d\n",
           GetEventCount());

    // Menghapus semua event
    ClearEvent();

    printf("Jumlah event setelah Clear: %d\n",
           GetEventCount());

    return 0;
}
