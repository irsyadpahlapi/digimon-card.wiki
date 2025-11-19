```---
config:
  theme: redux
---

flowchart TD
    subgraph UserUI["User Interface"]
        A1(["User"])
        SP["Starter Pack List"]
    end

    subgraph Backend["Backend/Repositories"]
        LG["ListGatcha"]
        API["Digimon API"]
        LS["LocalStorage"]
    end

    %% User interactions
    A1 -- "Buy Starter Pack" --> SP

    %% UI to Backend
    SP -- "getListGacha" --> LG
    LG -- "fetch data" --> API
    SP -- "Update MyCards" --> LS