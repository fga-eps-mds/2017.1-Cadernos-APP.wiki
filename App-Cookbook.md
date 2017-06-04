# Telas

## Todas as telas do app são um container(providas pelo react-redux)
### Para criar uma tela

Em "src/screens" crie uma pasta para a tela, ex: "src/screens/todos".

Crie um componente para a tela, ex: "src/screens/todos/todos.component.js"

No componente:
```javascript
import React, { Component } from 'react';

import { Container, Text } from 'native-base';

export default class Todos extends Component {
  render() {
    return (
      <Container>
         <Text>Todos !</Text>
      </Container>
    );
  }
}
```
> Toda tela tem um Container como seu componente básico.

Após criar o componente, crie um container para ele, ex: src/screens/todos/todos.container.js

No container, importe o componente e conect ele ao react-redux, ex:

```javascript
// connect irá "conectar" o componente ao redux
import { connect } from 'react-redux';

// O container e o componente devem estar na mesma pasta
import Todos from './todos.component';

// Actions "async" fazem requisições na API
import { asyncSetTodos } from '../actions/todos-actions';

// Função que mapea dados do state salvo no redux em "atributos" na forma de props
const mapStateToProps = (state) => {
  return {
    todos: state.todos
  }
}

// Função que mapea o "disparo de actions nos reducers" em "métodos" na forma de props
const mapDispatchToProps = (dispatch) => {
  return {
    fetchTodos() {
      dispatch(asyncSetTodos());
    }
  }
}

// Conectando o componente
const TodosContainer = connect(
  mapStateToProps,
  mapDispatchToProps
) (Todos);
```

Criado o container, adicione ele no export do modulo screens(src/screens/index.js):

```javascript
import TodosScreen from './todos/todos.container.js';

export {
  TodosScreen
}
```

Com isso a Screen já reconhecida dentro do modulo screens.
Agora vá até as rotas e crie uma rota para a tela(src/components/app-route/app-route.component.js):

```javascript
import React, { Component } from 'react';

import { Router, Scene } from 'react-native-router-flux';

import {
  TodosScreen
} from '../../screens';


export default class AppRouter extends Component {
  render() {
    return (
      <Router hideNavBar={true}>
        <Scene key="Todos" component={TodosScreen} />
      </Router>
    );
  }
}
```

Pronto, agora sempre que quiser acessar a tela, basta impotar "Actions" do "react-native-router-flux" e fazer
"Actions.ChaveDaTelaDefinidaNoRouter()", ex:

```javascript

import { Actions } from 'react-native-router-flux';

Actions.Todos();
```
```