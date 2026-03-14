let totalRows = 6;

for (let i = 1; i <= totalRows; i++) {

  let pattern = "";

  for (let j = 1; j <= i; j++) {

    if ((i + j) % 2 === 0) {
      pattern += "1 ";
    } else {
      pattern += "0 ";
    }

  }

  console.log(pattern.trim());
}
