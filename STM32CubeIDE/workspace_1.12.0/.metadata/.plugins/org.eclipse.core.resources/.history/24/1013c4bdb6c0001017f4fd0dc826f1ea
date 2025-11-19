#include <user_code.h>
#include <microphone.h>
#include <speaker.h>
#include <light.h>
#include <abstraction.h>
#include <debug_messages.h>
#include <layer3_generic.h>
#include <stdint.h>
#include <string.h>

extern int8_t my_parent_uart;
// =========================
// Global Variables
// =========================
uint8_t counter;         // General-purpose counter (unused in this code)
uint8_t x, y, z;          // Coordinates of the block in 3D space
uint8_t coordSet = 0;    // Flag to indicate whether coordinates are already set
uint8_t my_parent;
uint8_t my_children[6] = {0, 0, 0, 0, 0, 0};
uint8_t my_neighborhood[6] = {0, 0, 0, 0, 0, 0};
const uint8_t INITIATE_MSG = 1;
const uint8_t IS_CHILD_MSG = 2;
const uint8_t DT_TO_BB_MSG = 3;
const uint8_t NEIGHBOR_REMOVED_MSG = 3;


// =========================
// Enumerations
// =========================
//typedef enum portReferences {
//    NORTH, DOWN, EAST, WEST, SOUTH, UP, NUM_PORTS, UNDEFINED = 255
//} portReferences;        // Ports to connect to neighboring blocks

typedef enum debugMessages {
    CONFIGURATION, NEIGHBOR_REMOVED, NEIGHBOR_ADDED
} debugMessages;          // Types of debug messages

// =========================
// Coordinate Message Struct
// =========================
typedef struct {
    uint8_t message_type; // Type of message (1 = coordinate message)
    uint8_t x;             // X coordinate
    uint8_t y;             // Y coordinate
    uint8_t z;             // Z coordinate
    uint8_t color;
    uint8_t id;           // Block ID (new)
} coord_msg_t;

// =========================
// Coordinate Message Struct
// =========================
typedef struct {
    uint8_t message_type; // Type of message (3 = setColor message)
    uint8_t id;            // id
    uint8_t color;         // color index
} set_color_msg_t;

typedef struct {
    uint8_t message_type; // Type of message (4 = neighbor removed)
    uint8_t x;
    uint8_t y;
    uint8_t z;
} neigh_remove_msg_t;





// =========================
// Initialization function
// =========================
void BBinit() {

    // Initialize coordinates to zero
    x = 0;
    y = 0;
    z = 0;
    coordSet = 0;
    my_parent = 255; //This block doesn’t have a parent yet.

    for(uint8_t i=0; i<NB_SERIAL_PORT; i++) {
    	if(is_connected(i)) my_neighborhood[i] = 1;
    } /*NB_SERIAL_PORT is the total number of physical serial ports on the block.

		is_connected(i) is a function (from the abstraction layer) that checks if port i currently has a physical neighbor connected.

		If a port is connected, then we update the array my_neighborhood[i] = 1.

		This array tracks which ports have active neighbors.

		Ports with no neighbor remain 0.

		After this loop, my_neighborhood contains the initial state of all connections. */

    // If this block is the first block (ID = 1), it sets the initial coordinates
    if (getId() == 1) {
        sleep_sec(5); // Wait a bit for network to stabilize
        x =4; y=0; z=0;
        // Create a coordinate message for broadcasting
        coord_msg_t msg = {
            .message_type = INITIATE_MSG,
            .x = x,
            .y = y,
            .z = z,
            .color = (x + y + z) % NB_COLORS, //(New there was no color before)
            .id = getId()  // Each block sends *its own* ID (New°
        };

        coordSet = 1; // Mark coordinates as set

        // Broadcast the coordinates to all connected neighbors/interfaces
        send_broadcast_message((uint8_t *) &msg, sizeof(coord_msg_t), 1);

        // Set the LED color based on the sum of coordinates
        setColor((x + y + z) % NB_COLORS);

        // Encode neighborhood into 1 byte
        uint8_t encodedNeighborhood = 0;
        for (uint8_t i = 0; i < 6; i++) {
            if (my_neighborhood[i]) encodedNeighborhood |= (1 << i);
        }

        // Send configuration
        uint8_t dbgCoordmsg[7];
        dbgCoordmsg[0] = (uint8_t)CONFIGURATION;
        dbgCoordmsg[1] = (uint8_t)x;
        dbgCoordmsg[2] = (uint8_t)y;
        dbgCoordmsg[3] = (uint8_t)z;
        dbgCoordmsg[4] = (uint8_t)((x + y + z) % NB_COLORS);
        dbgCoordmsg[5] = (uint8_t)getId();
        dbgCoordmsg[6] = encodedNeighborhood;

        send_debug_message(dbgCoordmsg, sizeof(dbgCoordmsg));//it is msg that is sent through the original spanning tree to the pc through usb0
    }
}


void check_removed() {
	for(uint8_t i=0; i<NB_SERIAL_PORT; i++) {
		if(my_neighborhood[i] && !is_connected(i)) {
			my_neighborhood[i] = 0;
			my_children[i] = 0;

			int neigh_x, neigh_y, neigh_z;
			switch(i) {
			case MY_LEFT: neigh_x = x-1, neigh_y = y; neigh_z=z; break;
			case MY_RIGHT: neigh_x = x+1, neigh_y = y; neigh_z=z; break;
			case MY_TOP: neigh_x = x, neigh_y = y; neigh_z=z+1; break;
			case MY_BOTTOM: neigh_x = x, neigh_y = y; neigh_z=z-1; break;
			case MY_FRONT: neigh_x = x, neigh_y = y+1; neigh_z=z; break;
			case MY_BACK: neigh_x = x, neigh_y = y-1; neigh_z=z; break;
			};
			neigh_remove_msg_t msg = {
					.message_type = NEIGHBOR_REMOVED,
					.x = neigh_x,
					.y = neigh_y,
					.z = neigh_z
			};
			send_debug_message((uint8_t *)&msg, 4);
		}
	}
}




void check_added() {
	for(uint8_t i=0; i<NB_SERIAL_PORT; i++) {
		if(!my_neighborhood[i] && is_connected(i)) {
			if(getId() == 1 && i == MY_TOP) continue;
			my_neighborhood[i] = 1;
		    coord_msg_t msg = {
				.message_type = INITIATE_MSG,
				.x = x,
				.y = y,
				.z = z,
				.color = (x + y + z) % NB_COLORS, //(New there was no color before)
				.id = getId()  // Each block sends *its own* ID (New°
			};
		    sleep_sec(3);
			sendMessage(i,  (uint8_t *)&msg, sizeof(coord_msg_t), 1);
		}
	}
}

void updateNeighborhood() {
    static uint8_t last_neigh[6] = {0,0,0,0,0,0};
    uint8_t changed = 0;

    for (uint8_t i = 0; i < NB_SERIAL_PORT; i++) {
        uint8_t state = is_connected(i) ? 1 : 0;
        if (state != last_neigh[i]) {
            last_neigh[i] = state;
            my_neighborhood[i] = state;
            changed = 1;
        }
    }

    if (changed) {
        // Build message to digital twin
        uint8_t msg[12];
        msg[0] = CONFIGURATION;
        msg[1] = x;
        msg[2] = y;
        msg[3] = z;
        msg[4] = (x+y+z) % NB_COLORS;
        msg[5] = getId();
        for (uint8_t i = 0; i < 6; i++) msg[6+i] = my_neighborhood[i];

        send_debug_message(msg, 12);
    }
}


// =========================
// Main loop (empty for now)
// =========================
void BBloop() {
    // The loop can contain continuous tasks for the block
	check_removed();
	check_added();
	//updateNeighborhood();

}

// =========================
// Process incoming standard packet
// =========================
uint8_t process_standard_packet(L3_packet *packet) {
    uint8_t sender = packet->io_port; // Identify which port sent the message

    // --- INITIATE MESSAGE: coordinate propagation ---
    if (packet->packet_content[0] == INITIATE_MSG) {
        // If coordinates are already set, ignore this message
        if (coordSet) return 0;

        my_parent = sender;

        // Send acknowledgment: this block is a child
        uint8_t is_child_message[1] = {IS_CHILD_MSG};
        sendMessage(my_parent, is_child_message, 1, 0);

        // Cast packet content to coordinate message
        coord_msg_t *pkt = (coord_msg_t *)packet->packet_content;

        // Update coordinates based on the sender’s position
        switch (sender) {
            case MY_LEFT:   x = pkt->x + 1; y = pkt->y;     z = pkt->z;     break;
            case MY_BACK:   x = pkt->x;     y = pkt->y + 1; z = pkt->z;     break;
            case MY_RIGHT:  x = pkt->x - 1; y = pkt->y;     z = pkt->z;     break;
            case MY_FRONT:  x = pkt->x;     y = pkt->y - 1; z = pkt->z;     break;
            case MY_TOP:    x = pkt->x;     y = pkt->y;     z = pkt->z - 1; break;
            case MY_BOTTOM: x = pkt->x;     y = pkt->y;     z = pkt->z + 1; break;
        }

        coordSet = 1; // Mark coordinates as initialized

        // Prepare message to propagate coordinates to other neighbors
        coord_msg_t msg = {
            .message_type = INITIATE_MSG,
            .x = x,
            .y = y,
            .z = z,
            .id = getId() // Include the block ID
        };

        // Propagate to all connected ports except the sender
        for (uint8_t i = 0; i < NB_BUFFER_MAX; i++) {
            if (is_connected(i) && i != sender) {
                sendMessage(i, (uint8_t *)&msg, sizeof(coord_msg_t), 1);
            }
        }

        // Set LED color based on coordinates
        setColor((x + y + z) % NB_COLORS);

        // Encode the neighborhood array into 1 byte
        uint8_t encodedNeighborhood = 0;
        for (uint8_t i = 0; i < 6; i++) {
            if (my_neighborhood[i]) {
                encodedNeighborhood |= (1 << i); // set bit i if neighbor is connected
            }
        }

        // Sending positions x, y, z, color, ID, and 1-byte neighborhood
        uint8_t dbgCoordmsg[7]; // 1 type + 3 coords + 1 color + 1 ID + 1 neighbor byte = 7
        dbgCoordmsg[0] = (uint8_t)CONFIGURATION;
        dbgCoordmsg[1] = (uint8_t)x;
        dbgCoordmsg[2] = (uint8_t)y;
        dbgCoordmsg[3] = (uint8_t)z;
        dbgCoordmsg[4] = (uint8_t)((x + y + z) % NB_COLORS);
        dbgCoordmsg[5] = (uint8_t)getId();
        dbgCoordmsg[6] = encodedNeighborhood; // packed neighbor states

        if (my_parent_uart == -1)
            my_parent_uart = my_parent;

        send_debug_message(dbgCoordmsg, sizeof(dbgCoordmsg));
    }
    // --- CHILD MESSAGE: hierarchy update ---
    else if (packet->packet_content[0] == IS_CHILD_MSG) {
        my_children[sender] = 1;
    }

    // --- DT→BB MESSAGE: set color command ---
    else if (packet->packet_content[0] == DT_TO_BB_MSG) {
        set_color_msg_t *pkt = (set_color_msg_t *)packet->packet_content;

        // Forward raw message to DT (for visualization/logging)
        send_debug_message((uint8_t *)pkt, 3);

        if (getId() == pkt->id) {
            // Apply color locally
            setColor(pkt->color);
        } else {
            // Forward to children only
            uint8_t msg[3] = {pkt->message_type, pkt->id, pkt->color};
            for (uint8_t i = 0; i < NB_SERIAL_PORT; i++) {
                if (is_connected(i) && my_children[i] == 1) {
                    sendMessage(i, msg, 3, 1);
                }
            }
        }
    }

    return 0;
}

// =========================
// Placeholder for ACK and Unack packet processing
// =========================
void process_standard_ack(L3_packet *p) {}
void process_standard_unack(L3_packet *p) {}
