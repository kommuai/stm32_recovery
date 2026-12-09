# STM32H7 Recovery Guide for KommuAssist2

This guide and its included bootstub are for the STM32H7 in a KommuAssist2 only. Do not use them with another board or device model. You will need an ST-LINK programmer and STM32CubeProgrammer.

> **Important:** A full chip erase deletes the firmware and data stored in the STM32. Flashing the wrong file can stop the board from working.

## What you need

- The KommuAssist2 board you intend to recover
- An ST-LINK programmer and USB cable
- A computer with [STM32CubeProgrammer](https://www.st.com/en/development-tools/stm32cubeprog.html) installed
- This recovery file: [bootstub.stm32.bin](bootstub.stm32.bin)

## Recovery steps

1. **Turn the board off** and unplug its normal power.
2. **Open the KommuAssist2 case** to reach the programming interface. The orange arrow in this picture points to the programming port:

   ![Inside the KommuAssist2 case. The orange arrow points to the programming port.](images/programming-port.png)

3. **Connect the matching pins.** Connect each ST-LINK pin to the board pin with the same label:

   | ST-LINK | Board |
   | --- | --- |
   | 3.3V | 3.3 |
   | SWDIO | SWDIO |
   | SWCLK | SWCLK |
   | GND | GND |

   The ST-LINK's 3.3V pin powers the board. Do not connect another power source at the same time.

4. **Connect the ST-LINK to the computer** with its USB cable.
5. **Open STM32CubeProgrammer.** Select **ST-LINK** as the connection type, then click **Connect**.
6. **Erase the chip.** Find the erase controls, choose **Full chip erase**, and confirm. Wait for the erase to finish.
7. **Choose the recovery file.** Open the programming screen, browse to `bootstub.stm32.bin`, and select it.
8. **Check the start address.** Set the download/start address to **`0x08000000`**. If that address is already filled in, leave it as it is. Do not use a different address.
9. **Program the board.** Click the button to start programming. Wait until STM32CubeProgrammer reports that programming completed successfully.
10. **Check the board.** Disconnect in STM32CubeProgrammer, turn the board off, disconnect the ST-LINK, then power it on again. A successful recovery should make the red LED beside the STM32 chip blink quickly.

## If something goes wrong

- If STM32CubeProgrammer cannot connect, turn the board off and check that all four wires go to the matching labels. Then reconnect and try again.
- If erase or programming reports an error, stop and note the message. Check that you selected the supplied `.bin` file and used address `0x08000000`.
- If programming succeeds but the red LED does not blink quickly after power cycling, contact [support@kommu.ai](mailto:support@kommu.ai).
