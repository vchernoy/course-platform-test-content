```calc
input monthly = 200 in 0..5000
input rate = 6 in 0..12
input years = 20 in 1..40
fv = monthly * 12 * ((1 + rate / 100) ^ years - 1) / (rate / 100)
```

::edit[Monthly saving]{input=monthly step=50}

::slider[Annual return (%)]{input=rate step=0.5}

::edit[Years]{input=years step=1}

After **:value[years]** years you would have about **:value[fv]{format=fixed:0}**.
