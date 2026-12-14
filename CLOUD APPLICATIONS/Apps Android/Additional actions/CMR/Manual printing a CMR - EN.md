![Florisoft logo](https://raw.githubusercontent.com/florisoft/User.Manuals/main/fslogo.png)

# Set up the CMR printer and queue

These instructions apply to Final Outbound Check and Trolley Loading. **Scheduled** means the request is in the queue. The timer processes it afterwards.

Select the printer in Backoffice. The queue has no separate printer assignment. The timer uses the saved CMR print settings of the Florisoft user running it.

## Configure and test the printer

1. In **Constants → Timer**, identify the workstation and user running **Uitvoeren Queue** (process queue). Check that the task is enabled and runs regularly. Keep an existing queue on its current workstation.
2. On that workstation, verify that the Windows account running the timer can access the CMR printer. Print a Windows test page.
3. Sign in to Backoffice as the Florisoft user processing the queue. Select a test order in the invoice list and choose **Print CMR**.
4. In the print settings, select the CMR layout, set the destination to **Printer** and choose the printer. Save the settings and print the test order. Reopen the settings to verify that the selections were saved.
5. In the app, select **another test order** with no queued or printed CMR. Request one copy. Wait for the timer to process the queue and check that the correct CMR arrives at the selected printer.

## Scheduled but no printout?

Note the customer, order number and time. Check whether the queue task has run since the request. Ask your administrator to find the **CMRPrint** entry in the queue log. If it failed, check the order and layout availability. If it succeeded, check the Windows print queue on the timer workstation. If only one customer is affected, also check that customer's CMR layout and printer overrides. Avoid submitting another request while the first is pending.
