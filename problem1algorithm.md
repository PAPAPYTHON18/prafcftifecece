Algorithm
STEP 1:Input number of rows.
STEP 2:Input number of columns.
STEP 3:Compute totalseats = Rows + Columns.
STEP 4:Display Total Seats
STEP 5:End


PSEUDOCODE
Begin 
Input Rows
Input Columns

    TotalSeats = Rows * Columns 

    Display "Total Seats: ", totalseats
end

```mermaid
flowchart TD
    A([Start]) --> B[/Input Rows/]
    B -->D[/Input Columns/]
    D -->F[TotalSeats = Rows * Columns]
    F -->G[/Display totalseats/]
    G -->H([End])

