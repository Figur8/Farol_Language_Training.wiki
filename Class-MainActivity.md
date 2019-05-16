# Variables(Global)
## Spinner spinner
_Instancia o dropdown_

## Toolbar toolbar

## DrawerLayout drawer

## NavigationView navigationView

## ImageView talk

## User user

## FirebaseAuth auth
_Instancia o firebase na classe_

## ActionBarDrawerToggle toggle
O ActionBarDrawerToggle configura o ícone do aplicativo localizado à esquerda da barra de ação ou da barra de ferramentas para abrir e fechar o Navigation Drawer.
Para poder criar uma instância de ActionBarDrawerToggle, precisamos fornecer os seguintes parâmetros:
1. Um contexto pai – por exemplo, pode ser a própria Activity, enquanto em um Fragment você chama getActivity();
2. Uma instância do DrawerLayout para vincular à ActionBar da Activity;
3. Uma instância da ToolBar para vincular o DrawerLayout a mesmo;
4. As Strings para as operações de abertura e fechamento respectivamente(para acessibilidade)
Obs. Não esquecer de adicionar as strings dentro do strings.xml
_______________________________________________________
_______________________________________________________
# Methods
## onBackPressed() : void{}
### //TODO - Verificar se esse DrawerLayout privado não é redundancia desnecessária
Gerencia o menu lateral

## onCreateOptionsMenu(Menu menu) : boolean {
 menu - Parâmetro utilizado para o método manipular o xml do tipo menu.
}
Gerencia o menu superior direito.

## onOptionsItemSelected(MenuItem item) : boolean {
 Item - Captura o id para manipular dentro das condicionais.
}
Gerencia o processo de logout e feedback.

## onNavigationItemSelected(MenuItem item) : boolean{
 
}

## getChat() : void{}
## authVerify() : void{}

_______________________________________________________