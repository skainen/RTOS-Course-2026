# ESP32-S3 Dual-Core Producer–Consumer–Monitor

Lecture 12 assignment: Multicore Systems. ESP32-S3 DevKitC-1, simulated sensor data, Serial Monitor at 115200 baud.

## 1. Application architecture

```
Producer Task (Core 0)
    | SensorReading { sequence, value, producedAt }
    | FreeRTOS queue, length 8
    v
Consumer Task (Core 1)
    | writes (statisticsMutex)
    v
SharedStatistics { sampleCount, sum, runningAverage, minimum, maximum, droppedSamples }
    ^ reads (statisticsMutex)
    |
Monitor = Arduino loop()
```

Data moves in one direction: the producer generates readings, the queue carries them to the consumer, the consumer turns them into statistics, and the monitor reports those statistics periodically.

## 2. Producer Task

- Runs pinned to Core 0, with one iteration every 500 ms (`vTaskDelayUntil`).
- Generates a simulated temperature reading (a repeating ramp from 22.0 °C to 24.8 °C).
- Gives every reading a sequence number and a timestamp, then sends it to the queue with `xQueueSend`.
- Never touches the shared statistics. If the queue is still full after 100 ms, it drops the reading and prints `queue full, dropped seq=…`.

## 3. Consumer Task

- Runs pinned to Core 1. Blocks on `xQueueReceive(..., portMAX_DELAY)`, so it uses no CPU while the queue is empty.
- For each reading, takes the mutex, updates count, sum, average, min, max and dropped-sample count, copies a snapshot, and releases the mutex.
- Prints the snapshot after the mutex has been released.

## 4. Monitor

The Arduino `loop()` acts as a lightweight supervisor. Every 3 s it takes the mutex, copies the whole statistics struct, releases the mutex, and prints the copy. This lets the system be observed independently of the consumer, and it shows a second context safely reading data that another task is writing.

## 5. Why the Producer and Consumer use different cores

The ESP32-S3 has two cores. When the tasks are pinned to separate cores, data generation and data processing run truly in parallel, and a slow consumer does not take CPU time away from the producer. Pinning also makes the behaviour predictable and visible in the output (`Core 0` / `Core 1`). It also makes the point that data passed between cores needs proper synchronisation: here, the queue and the mutex.

## 6. Why a queue is used

- The queue is a thread-safe FIFO provided by FreeRTOS. Each reading is copied into it as a whole, so the consumer never sees a half-written reading, and producer and consumer share no variables.
- It decouples the two tasks in time. Short bursts are buffered (up to 8 readings), and the consumer can sleep until data arrives instead of polling.
- It provides back-pressure: when it is full, `xQueueSend` times out, and the producer knows the reading was dropped.

## 7. Why the shared statistics require a mutex

The consumer writes `SharedStatistics` from one task, and the monitor reads it from another. Updating the struct takes several separate writes. Without a mutex, the monitor could copy it halfway through an update, for example getting a new `sampleCount` together with an old `runningAverage`. The mutex makes "update all fields" and "copy all fields" happen one at a time, never overlapping.

Both sides hold the mutex only for the update or copy. Printing and delays happen after it is released, so neither side blocks the other for long.

## 8. Changes from the lecture demonstration

Two extensions from the assignment list:

**Controlled consumer delay (queue pressure).** Between 30 s and 45 s of every 60 s cycle, the consumer waits an extra 1500 ms after each reading. The producer still sends one every 500 ms, so the queue fills to 8/8 and the producer starts dropping readings. When the slow phase ends, the consumer clears the backlog. The delay runs after the mutex is released, so the monitor keeps reporting normally during the slow phase. The setting `ENABLE_QUEUE_PRESSURE` turns it off.

**Dropped-sample counter.** The consumer remembers the next sequence number it expects. A jump means readings were dropped, and the size of the jump is added to `droppedSamples` in the shared statistics, under the mutex. The producer still never accesses shared data. If taking the mutex times out, the gap is kept locally and added on the next update.

Output changes: the Consumer and Monitor lines show `dropped=`, the Monitor also shows the queue fill level (`queue=n/8`), and the consumer prints `SLOW PHASE START` / `SLOW PHASE END` and marks readings handled in the slow phase with `[slow]`.

## 9. Compile, upload and test

**Wokwi**
1. Open the project and replace `sketch.ino` with this one. `diagram.json` contains just the ESP32-S3 DevKitC-1.
2. Press **Start simulation**. The Serial Monitor opens automatically.

**Arduino IDE (real board)**
1. Install the **esp32 by Espressif Systems** board package (Boards Manager).
2. Select the board **ESP32S3 Dev Module** and the board's USB serial port.
3. Click **Upload**. If the upload doesn't start, hold **BOOT** and press **RESET**.
4. Open the Serial Monitor at **115200 baud**.

**Test**
- Check that Producer lines say `Core 0` and Consumer lines say `Core 1`.
- Check that sequence numbers increase and the statistics update with each reading.
- A Monitor line should appear about every 3 s.
- Wait at least 45 s. During the slow phase, `queue=` should reach 8/8, the producer should print `queue full, dropped seq=…`, and `dropped=` should increase (about 12 per slow phase). The monitor should keep printing throughout, with no `mutex timeout`.

## 10. Serial Monitor

```
[Monitor  | Core 1] count=60 avg=23.35 min=22.00 max=24.80 dropped=0 queue=4/8
[Producer | Core 0] seq=64 value=22.00 queued=5
[Consumer | Core 1] seq=60 avg=23.35 min=22.00 max=24.80 count=61 dropped=0 [slow]
[Producer | Core 0] seq=65 value=22.40 queued=5
[Producer | Core 0] seq=66 value=22.80 queued=6
[Producer | Core 0] seq=67 value=23.20 queued=7
[Consumer | Core 1] seq=61 avg=23.36 min=22.00 max=24.80 count=62 dropped=0 [slow]
[Producer | Core 0] seq=68 value=23.60 queued=7
[Producer | Core 0] seq=69 value=24.00 queued=8
[Monitor  | Core 1] count=62 avg=23.36 min=22.00 max=24.80 dropped=0 queue=8/8
[Producer | Core 0] seq=70 value=24.40 queued=8
[Consumer | Core 1] seq=62 avg=23.38 min=22.00 max=24.80 count=63 dropped=0 [slow]
[Producer | Core 0] queue full, dropped seq=71
[Producer | Core 0] queue full, dropped seq=72
[Producer | Core 0] seq=73 value=22.40 queued=8
[Consumer | Core 1] seq=63 avg=23.40 min=22.00 max=24.80 count=64 dropped=0 [slow]
[Producer | Core 0] queue full, dropped seq=74
[Producer | Core 0] queue full, dropped seq=75
[Monitor  | Core 1] count=64 avg=23.40 min=22.00 max=24.80 dropped=0 queue=8/8
[Producer | Core 0] seq=76 value=23.60 queued=8
[Consumer | Core 1] seq=64 avg=23.38 min=22.00 max=24.80 count=65 dropped=0 [slow]
[Producer | Core 0] queue full, dropped seq=77
[Producer | Core 0] queue full, dropped seq=78
[Producer | Core 0] seq=79 value=24.80 queued=8
[Consumer | Core 1] seq=65 avg=23.36 min=22.00 max=24.80 count=66 dropped=0 [slow]
[Producer | Core 0] queue full, dropped seq=80
[Producer | Core 0] queue full, dropped seq=81
[Monitor  | Core 1] count=66 avg=23.36 min=22.00 max=24.80 dropped=0 queue=8/8
[Producer | Core 0] seq=82 value=22.80 queued=8
[Consumer | Core 1] seq=66 avg=23.36 min=22.00 max=24.80 count=67 dropped=0 [slow]
[Producer | Core 0] queue full, dropped seq=83
[Producer | Core 0] queue full, dropped seq=84
[Producer | Core 0] seq=85 value=24.00 queued=8
[Consumer | Core 1] seq=67 avg=23.35 min=22.00 max=24.80 count=68 dropped=0 [slow]
[Producer | Core 0] queue full, dropped seq=86
[Producer | Core 0] queue full, dropped seq=87
[Monitor  | Core 1] count=68 avg=23.35 min=22.00 max=24.80 dropped=0 queue=8/8
[Consumer | Core 1] ---- SLOW PHASE END ----
[Producer | Core 0] seq=88 value=22.00 queued=8
[Consumer | Core 1] seq=68 avg=23.36 min=22.00 max=24.80 count=69 dropped=0
[Consumer | Core 1] seq=69 avg=23.37 min=22.00 max=24.80 count=70 dropped=0
[Consumer | Core 1] seq=70 avg=23.38 min=22.00 max=24.80 count=71 dropped=0
[Consumer | Core 1] seq=73 avg=23.37 min=22.00 max=24.80 count=72 dropped=2
[Consumer | Core 1] seq=76 avg=23.37 min=22.00 max=24.80 count=73 dropped=4
[Consumer | Core 1] seq=79 avg=23.39 min=22.00 max=24.80 count=74 dropped=6
[Consumer | Core 1] seq=82 avg=23.38 min=22.00 max=24.80 count=75 dropped=8
[Consumer | Core 1] seq=85 avg=23.39 min=22.00 max=24.80 count=76 dropped=10
[Consumer | Core 1] seq=88 avg=23.37 min=22.00 max=24.80 count=77 dropped=12
[Producer | Core 0] seq=89 value=22.40 queued=1
[Consumer | Core 1] seq=89 avg=23.36 min=22.00 max=24.80 count=78 dropped=12
[Producer | Core 0] seq=90 value=22.80 queued=1
[Consumer | Core 1] seq=90 avg=23.35 min=22.00 max=24.80 count=79 dropped=12
[Producer | Core 0] seq=91 value=23.20 queued=1
[Consumer | Core 1] seq=91 avg=23.35 min=22.00 max=24.80 count=80 dropped=12
[Producer | Core 0] seq=92 value=23.60 queued=1
[Consumer | Core 1] seq=92 avg=23.35 min=22.00 max=24.80 count=81 dropped=12
[Producer | Core 0] seq=93 value=24.00 queued=1
[Consumer | Core 1] seq=93 avg=23.36 min=22.00 max=24.80 count=82 dropped=12
[Monitor  | Core 1] count=82 avg=23.36 min=22.00 max=24.80 dropped=12 queue=0/8
[Producer | Core 0] seq=94 value=24.40 queued=1
```

