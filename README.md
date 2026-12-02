<div align="center">

# MeioFio

**Deixe memórias no mapa e descubra as que outras pessoas deixaram perto de você.**

<img src="assets/branding.webp" alt="Identidade visual e telas do MeioFio" width="100%" />

<br />

<br />

[![Swift](https://img.shields.io/badge/Swift-5-F05138?style=for-the-badge&logo=swift&logoColor=white)](https://www.swift.org/) [![SwiftUI](https://img.shields.io/badge/SwiftUI-iOS_26-0A84FF?style=for-the-badge&logo=swift&logoColor=white)](https://developer.apple.com/xcode/swiftui/) [![MapKit](https://img.shields.io/badge/MapKit-Apple_Maps-000000?style=for-the-badge&logo=apple&logoColor=white)](https://developer.apple.com/documentation/mapkit) [![Core Location](https://img.shields.io/badge/Core_Location-GPS-34C759?style=for-the-badge&logo=apple&logoColor=white)](https://developer.apple.com/documentation/corelocation) [![Firebase](https://img.shields.io/badge/Firebase-12.5-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/) [![Combine](https://img.shields.io/badge/Combine-Reactive-FF2D55?style=for-the-badge&logo=apple&logoColor=white)](https://developer.apple.com/documentation/combine) [![Xcode](https://img.shields.io/badge/Xcode-26-147EFB?style=for-the-badge&logo=xcode&logoColor=white)](https://developer.apple.com/xcode/) ![GitHub Stars](https://img.shields.io/github/stars/bptiago/MeioFio?style=for-the-badge)

<samp>
  <a href="#sobre">Sobre</a>&nbsp;•&nbsp;
  <a href="#funcionalidades">Funcionalidades</a>&nbsp;•&nbsp;
  <a href="#tecnologias">Tecnologias</a>&nbsp;•&nbsp;
  <a href="#geolocalização-e-monitoramento">Geolocalização</a>&nbsp;•&nbsp;
  <a href="#arquitetura">Arquitetura</a>&nbsp;•&nbsp;
  <a href="#executar">Executar</a>&nbsp;•&nbsp;
  <a href="#equipe">Equipe</a>
</samp>

</div>

---

## Sobre

MeioFio é um app iOS de memórias geolocalizadas. Quem usa o app registra um texto no lugar exato onde está, e o registro aparece como um pin no mapa para outras pessoas. Para ler uma memória, é preciso estar perto dela.

Pins roxos (cadeado) são memórias fora do alcance. Pins laranjas (envelope) são memórias que você já pode abrir. Cada memória tem título, texto e assinatura de quem a escreveu, e pode ser salva no perfil para consultar depois.

<div align="center">
  <img src="assets/mockup-mapa.webp" alt="Mapa do MeioFio com pins de memórias e o cartão de uma memória aberta" width="80%" />
</div>

## Funcionalidades

| Recurso | Descrição |
|---|---|
| Mapa de memórias | Mapa com a localização do usuário, que segue a direção do aparelho, e pins das memórias da região. |
| Descoberta por proximidade | Memórias a até 200 m ficam disponíveis para leitura. As mais distantes aparecem bloqueadas. |
| Criar memória | Título e texto gravados nas coordenadas atuais do usuário. |
| Memórias salvas | Salve memórias de outras pessoas e veja a lista no perfil, nas abas "Criadas" e "Salvas". |
| Feedback tátil | Vibração quando novas memórias são encontradas perto do usuário. |
| Conta | Cadastro, login, desconexão e exclusão de conta com Firebase Authentication. |
| Permissão de localização | Tela dedicada que explica por que o app precisa da localização antes de pedir acesso. |

## Tecnologias

<div align="center">

| Camada | Tecnologia |
|---|---|
| Linguagem | Swift 5 |
| Interface | SwiftUI (alvo iOS 26) |
| Mapas | MapKit |
| Localização | Core Location (`CLLocationManager`) |
| Autenticação | Firebase Authentication |
| Banco de dados | Cloud Firestore |
| Outros serviços Firebase | Realtime Database, Cloud Storage, Performance Monitoring |
| Programação reativa | Combine e `async/await` |
| Arquitetura | MVVM |
| Gerenciador de pacotes | Swift Package Manager (`firebase-ios-sdk` 12.5+) |
| IDE | Xcode |

</div>

## Geolocalização e monitoramento

A localização do usuário é o núcleo do app. Ela define quais memórias aparecem, quais podem ser lidas e onde uma nova memória é gravada.

- **Monitoramento contínuo.** O `LocationService` envolve o `CLLocationManager` e publica a posição atual com `@Published`. O app pede a permissão "ao usar o app" (`WhenInUse`).
- **Atualização por deslocamento.** O `distanceFilter` de 30 m faz o sistema avisar o app só quando o usuário se move o suficiente. A cada aviso, o `MapViewModel` recalcula a distância até cada memória e atualiza quais estão acessíveis.
- **Busca geoespacial no Firestore.** O app calcula uma caixa delimitadora (latitude e longitude mínima e máxima) a partir do raio em metros e consulta o Firestore por esse intervalo. A carga inicial usa raio de 400 m e as buscas seguintes, 500 m.
- **Raio de leitura.** Dentro da caixa, a distância real entre pontos (`CLLocation.distance(from:)`) separa as memórias em disponíveis (menos de 200 m) e indisponíveis.
- **Atualização periódica.** Enquanto o mapa está aberto, uma tarefa assíncrona consulta o Firebase a cada 1 minuto. Se aparecerem memórias novas por perto, elas entram no mapa e o app vibra.
- **Mapa.** O MapKit renderiza o mapa e os pins personalizados. A câmera usa `.userLocation(followsHeading: true)` para acompanhar o usuário.

## Arquitetura

O app segue **MVVM** sobre uma camada de serviços. As Views só descrevem a interface e reagem ao estado publicado. As ViewModels concentram a lógica de cada tela. Os serviços isolam Firebase e Core Location atrás de protocolos.

```mermaid
flowchart LR
    V["View<br/>(SwiftUI)"] -->|ações do usuário| VM["ViewModel<br/>(ObservableObject)"]
    VM -->|@Published| V
    VM --> M["Model<br/>(Memory, User)"]
    VM --> S["Services<br/>(Auth, Firestore, Location)"]
    S --> FB[("Firebase<br/>Auth + Firestore")]
    S --> CL["Core Location"]
    V --> MK["MapKit"]
```

| Camada | Responsabilidade | Exemplos |
|---|---|---|
| View | Interface em SwiftUI, sem regra de negócio. | `MapView`, `LoginView`, `ProfileView` |
| ViewModel | Estado da tela, validação e orquestração dos serviços. | `MapViewModel`, `LoginViewModel`, `RegisterViewModel`, `ProfileViewModel` |
| Model | Estruturas de dados e erros do domínio. | `Memory`, `User`, `FirestoreException` |
| Service | Acesso a Firebase e à localização, atrás de protocolos. | `AuthenticationService`, `FirestoreService<T>`, `LocationService` |
| Manager | Estado compartilhado do app, injetado como `EnvironmentObject`. | `UserManager`, `PermissionManager` |

### Estrutura de pastas

```
Camaroes/
├── CamaroesApp.swift        # Ponto de entrada e configuração do Firebase
├── Managers/                # UserManager, PermissionManager
├── Models/                  # Memory, User, enums, exceções e extensões
├── Protocols/               # AuthProtocol, FirestoreProtocol, MemoryProtocol, UserProtocol
├── Screens/
│   ├── Components/          # Botões, inputs, toast e tab bar customizada
│   ├── Login/               # View + ViewModel
│   ├── Register/            # View + ViewModel
│   ├── Map/                 # View + ViewModel + overlays e marcadores
│   ├── Profile/             # View + ViewModel
│   ├── Permission/
│   └── Start/
├── Services/                # AuthenticationService, FirestoreService, LocationService
└── Utils/                   # HapticPlayer, KeyboardObserver, MemoryCache
```

## Executar

**Requisitos:** Mac com Xcode compatível com iOS 26 e um projeto no [Firebase](https://console.firebase.google.com/).

```bash
git clone https://github.com/bptiago/MeioFio.git
cd MeioFio
open MeioFio.xcodeproj
```

1. No console do Firebase, registre um app iOS com o bundle id `com.tiagoprestes.Camaroes`, ou altere o bundle id no Xcode para o seu.
2. Ative **Authentication** (e-mail e senha) e crie um banco **Cloud Firestore**.
3. Baixe o `GoogleService-Info.plist` e adicione ao target `Camaroes` no Xcode. O arquivo não é versionado.
4. Aguarde o Xcode resolver os pacotes do Swift Package Manager.
5. Rode no simulador ou em um iPhone e permita o acesso à localização.

> No simulador, use **Features > Location** para simular a posição e o deslocamento do usuário.

## Equipe

<div align="center">

<table width="900">
  <tr>
    <th colspan="6">Designers</th>
  </tr>
  <tr>
    <td colspan="2" align="center" width="300">
      <b>Célia Rafaelli Vieira</b><br />
      <a href="https://www.linkedin.com/in/celia-rafaelli-vieira/">LinkedIn</a>
    </td>
    <td colspan="2" align="center" width="300">
      <b>Gabriela Portugal</b><br />
      <a href="https://www.linkedin.com/in/gabrielaportugal/">LinkedIn</a>
    </td>
    <td colspan="2" align="center" width="300">
      <b>Luiza Gomide</b><br />
      <a href="https://www.linkedin.com/in/luizagomide/">LinkedIn</a> • <a href="https://www.luizagomide.com">Portfólio</a>
    </td>
  </tr>
  <tr>
    <th colspan="6">Programadores</th>
  </tr>
  <tr>
    <td colspan="3" align="center" width="450">
      <b>Tiago Prestes</b><br />
      <a href="https://github.com/bptiago">GitHub</a> • <a href="https://www.linkedin.com/in/bptiago/">LinkedIn</a>
    </td>
    <td colspan="3" align="center" width="450">
      <b>Joje Mendes</b><br />
      <a href="https://github.com/jojepe">GitHub</a>
    </td>
  </tr>
</table>

</div>
