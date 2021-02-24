Searching through the database has some bonus rules to it

| Syntax | description | Example |
|--------|-------------|--------------|
| {term} | Looks for any map with tags that contain the search term | forest |
| -{term} | Excludes any maps with tags that contain the search term | -river |
| "{term}" | Looks for any map that with tags that exactly match the search term | "cave"
| uploader:{term} | Looks for any map who's uploader exactly matches the search term | uploader:nick |
| {number}x{number2} | Looks for any map who's grid with exactly matches the width of number and grid height exactly matches number 2 | 22x33 |
| >{number}x<{number2} | Looks for any map who's grid width is bigger than number and grid height is smaller than number2 (you can use < or > on either side aswell) | >10x<100 |
|  {number}*x{number2}* | Looks for any map who's grid width matches number and the number in the column marked by a star can be any number, and grid height matches number 2 also with any number in the column marked by a star | 2*x3* |