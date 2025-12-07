# TrackOne

## Descrição
TrackOne é um aplicativo desenvolvido para ajudar usuários a gerenciar empréstimos informais entre amigos, família e conhecidos. O objetivo é facilitar o controle de valores, datas, lembretes e cobranças via WhatsApp.

## Estrutura do Projeto
A estrutura do projeto é organizada da seguinte forma:

```
trackone
├── android
├── ios
├── lib
│   ├── main.dart
│   ├── models
│   │   ├── loan.dart
│   │   ├── debtor.dart
│   │   ├── reminder.dart
│   │   └── user.dart
│   ├── services
│   │   ├── firebase_service.dart
│   │   ├── firestore_service.dart
│   │   └── whatsapp_service.dart
│   ├── providers
│   │   ├── auth_provider.dart
│   │   ├── loan_provider.dart
│   │   └── ads_provider.dart
│   ├── screens
│   │   ├── splash
│   │   │   └── splash_screen.dart
│   │   ├── home
│   │   │   └── home_screen.dart
│   │   └── loan
│   │       └── new_loan_screen.dart
│   ├── widgets
│   │   ├── loan_card.dart
│   │   └── summary_card.dart
│   └── utils
│       └── constants.dart
├── assets
│   └── images
│       └── .gitkeep
├── functions
│   └── README.md
├── pubspec.yaml
├── README.md
└── .gitignore
```

## Instruções para Configuração

1. **Clonar o Repositório**
   - Use o comando:
     ```
     git clone <URL do repositório>
     ```

2. **Instalar Dependências**
   - Navegue até o diretório do projeto e execute:
     ```
     flutter pub get
     ```

3. **Configurar Firebase**
   - Utilize o FlutterFire CLI para configurar o Firebase:
     ```
     flutterfire configure
     ```
   - Adicione o arquivo `google-services.json` na pasta `android/app`.

4. **Executar o Aplicativo**
   - Para rodar o aplicativo no Android, use:
     ```
     flutter run
     ```

## Notas
- Certifique-se de seguir as instruções para gerar o SHA-1 e configurar o AdMob.
- **Atenção:** Não usar nome Utilix — projeto é TrackOne.

## Próximos Passos
- Implementar as funcionalidades de gerenciamento de empréstimos.
- Integrar notificações locais e WhatsApp.
- Adicionar suporte a anúncios via AdMob.

## Commits Sugeridos
- "feat: scaffold inicial TrackOne"
- "feat: implementação do modelo Loan"
- "feat: integração com Firebase" 

Sinta-se à vontade para contribuir e melhorar o projeto!