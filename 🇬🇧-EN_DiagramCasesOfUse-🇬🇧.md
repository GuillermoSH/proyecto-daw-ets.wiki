<p align="center">
    <a href="https://github.com/GuillermoSH/proyecto-daw-ets/blob/main/Imagenes/DiagramOfCasesOfUseIZG.png">
    <img src="https://github.com/GuillermoSH/proyecto-daw-ets/blob/main/Imagenes/DiagramOfCasesOfUseIZG.png" alt="DiagramCasesOfUse">
    </a>
</p>

## Specification of actors.-

#### User:

| **Actor** | **User** |
| ------------- | ------------- |
| Description | That person who will enter the client's website |
| Features |   |
| Relationships |   |
| References | **Reject, Accept and Redeem** |
| Notes |   |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |

#### Developer:

| **Actor** | **Developer** |
| ------------- | ------------- |
| Description | IZG video game developer |
| Features | |
| Relationships | Client |
| References | **Offer Game** |
| Notes | |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |

#### Client:

| **Actor** | **Client** |
| ------------- | ------------- |
| Description | Owner of the website where the videogame is advertised |
| Features | |
| Relationships | Developer |
| References | **Advertise Game and Store** |
| Notes |   |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |

## Specification of use cases.-

#### Reject:

| **CU Use Cases** | **Reject** |
| ------------- | ------------- |
| Fonts | The document is based on [this image](https://github.com/GuillermoSH/proyecto-daw-ets/blob/main/Imagenes/DiagramaCasosUsoIZG.png) |
| Actor | User |
| Description | The user will be able to reject the advertising of the game on the client's page |
| Basic Flow | The user will reject advertising |
| Pre-conditions |   |
| Post-conditions |   |
| Requirements |   |
| Notes |   |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |

#### Accept:

| **CU Use Cases** | **Accept** |
| ------------- | ------------- |
| Fonts | The document is based on [this image](https://github.com/GuillermoSH/proyecto-daw-ets/blob/main/Imagenes/DiagramaCasosUsoIZG.png) |
| Actor | User |
| Description | The user will be able to accept the advertising of the game on the client's page or go to the store to redeem his currency |
| Basic Flow | The user will accept advertising |
| Pre-conditions |   |
| Post-conditions |   |
| Requirements |   |
| Notes |   |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |

#### Redeem:

| **CU Use Cases** | **Redeem** |
| ------------- | ------------- |
| Fonts | The document is based on [this image](https://github.com/GuillermoSH/proyecto-daw-ets/blob/main/Imagenes/DiagramaCasosUsoIZG.png) |
| Actor | User |
| Description | The user will be able to exchange the currency of the video game in the client's store |
| Basic Flow | The user will exchange the winnings in the game in the store having been previously identified |
| Pre-conditions | Authenticate |
| Post-conditions | Store |
| Requirements | Authenticate in the customer's store |
| Notes |   |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |

#### Authenticate:

| **CU Use Cases** | **Authenticate** |
| ------------- | ------------- |
| Fonts | The document is based on [this image](https://github.com/GuillermoSH/proyecto-daw-ets/blob/main/Imagenes/DiagramaCasosUsoIZG.png) |
| Actor | User |
| Description | The user will be authenticated to be able to access the store offered by the client to exchange the coins obtained within the game |
| Basic Flow | The user will have to authenticate before redeeming the winnings in the game |
| Pre-conditions |   |
| Post-conditions | Redeem |
| Requirements |   |
| Notes |   |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |

#### Shop:

| **CU Use Cases** | **Shop** |
| ------------- | ------------- |
| Fonts | The document is based on [this image](https://github.com/GuillermoSH/proyecto-daw-ets/blob/main/Imagenes/DiagramaCasosUsoIZG.png) |
| Actor | Client and User |
| Description | The user will enter the store to redeem what they have earned within the game, while the client is the one who offers their products to be redeemed within the store |
| Basic Flow | The user will exchange the winnings in the game and the client will be the one who offers the products |
| Pre-conditions | Redeem |
| Post-conditions |   |
| Requirements |   |
| Notes |   |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |

#### Advertise Game:

| **CU Use Cases** | **Advertise Game** |
| ------------- | ------------- |
| Fonts | The document is based on [this image](https://github.com/GuillermoSH/proyecto-daw-ets/blob/main/Imagenes/DiagramaCasosUsoIZG.png) |
| Actor | Client |
| Description | The client advertises on his own website the game that the developer has previously offered him |
| Basic Flow | The client advertises the game that the developer has previously offered |
| Pre-conditions | Offer Game |
| Post-conditions |   |
| Requirements |   |
| Notes |   |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |

#### Offer Game:

| **CU Use Cases** | **Offer Game** |
| ------------- | ------------- |
| Fonts | The document is based on [this image](https://github.com/GuillermoSH/proyecto-daw-ets/blob/main/Imagenes/DiagramaCasosUsoIZG.png) |
| Actor | Client and Developer |
| Description | The developer offers the client its video game so that it can be advertised on its website and users can access the video game through it |
| Basic Flow | The developer offers the game to the client |
| Pre-conditions |   |
| Post-conditions |   |
| Requirements |   |
| Notes |   |
| Author | Guillermo and Jonathan |
| Date | 24/03/2022 |