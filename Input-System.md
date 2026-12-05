# Input System

ModuOS routes keyboard and mouse input through the event queue and exposes it to userland
via DevFS. PS/2 is handled in-kernel; USB HID is handled by the `uuhci`/`usbmaster` SQRM
stack and feeds the same event queue.

## PS/2 Driver

**File**: `src/drivers/input/ps2/ps2.c`

### PS/2 Ports

```c
#define PS2_DATA_PORT    0x60
#define PS2_STATUS_PORT  0x64
#define PS2_COMMAND_PORT 0x64
```

### PS/2 Controller

- **Port 1**: Keyboard (IRQ 1)
- **Port 2**: Mouse (IRQ 12)

### Keyboard

**Scan codes**: Set 1 (XT compatible).

**Reading keyboard**:

```c
uint8_t scancode = inb(PS2_DATA_PORT);
KeyCode key = scancode_to_keycode(scancode, extended);
```

The IRQ handler (`keyboard_irq_handler`) pushes events into the global queue.

### Mouse

**Packet format** (3 bytes):

```text
Byte 0: Status flags
  Bit 0: Left button
  Bit 1: Right button
  Bit 2: Middle button
  Bit 4: X sign
  Bit 5: Y sign
Byte 1: X movement (-256 to +255)
Byte 2: Y movement (-256 to +255)
```

## Event System

**File**: `include/moduos/kernel/events/events.h`

```c
typedef enum {
    EVENT_NONE = 0,
    EVENT_KEY_PRESSED,
    EVENT_KEY_RELEASED,
    EVENT_CHAR_INPUT,
    EVENT_MOUSE_MOVE,
    EVENT_MOUSE_BUTTON,
    EVENT_VT_SWITCH
} EventType;

typedef struct Event {
    EventType type;
    uint64_t timestamp;
    union {
        KeyboardEventData keyboard;
        MouseEventData mouse;
    } data;
} Event;
```

The queue holds `EVENT_QUEUE_SIZE` (64) events.

### Event API

```c
void  event_init(void);
bool  event_push(Event *event);
bool  event_poll(Event *out_event);   /* non-blocking */
Event event_wait(void);               /* blocking */
bool  event_pending(void);
void  event_clear(void);

uint8_t event_get_modifiers(void);
void    event_update_modifiers(KeyCode keycode, bool pressed);
KeyCode scancode_to_keycode(uint8_t scancode, bool extended);
```

Helper constructors include `event_create_key_pressed()`, `event_create_key_released()`,
and `event_create_char_input()`.

## Input Abstraction

**File**: `src/drivers/input/input.c`

`input_init()` brings up the PS/2 keyboard and installs IRQ 1. The line editor used by
Zenith and userland apps reads from `$/dev/input/kbd0`, handles echo and backspace, and
drains `$/dev/input/event0` after Enter so keystrokes are not replayed.

```c
int   input_init(void);
char *input(void);                         /* static buffer; not thread-safe */
void  replace_input_line(const char *text); /* shell history browsing */
void  keyboard_irq_handler(void);
```

Userland wrappers live in `userland/libc/moduos.h`:

```c
ssize_t input_line_to_buffer(char *buf, size_t maxlen);
void    input_flush_events(void);
void    input_flush(void);
```

## USB Input

In-kernel USB has been retired. USB keyboards and mice are handled by the `uuhci` and
`usbmaster` SQRM modules. The HID helpers in `input.h`
(`usb_process_keyboard_report`, `usb_hid_to_keycode`, `hid_keycode_to_ascii`) feed the
same event queue as PS/2.

## DevFS Nodes

| Path | Purpose |
| :--- | :--- |
| `$/dev/input/kbd0` | Line-oriented keyboard input |
| `$/dev/input/event0` | Raw event stream |

## Next Steps

- [Device Drivers](Device-Drivers.md) - Driver architecture
- [Interrupt Handling](Interrupt-Handling.md) - IRQ handlers
- [DevFS](DevFS.md) - Device filesystem nodes
