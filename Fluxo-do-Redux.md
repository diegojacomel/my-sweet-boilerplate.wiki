Este tutorial visa explicar como ocorre o fluxo do Redux, neste boilerplate.

 1. Identificar a necessidade de um método, em um [componente](https://github.com/diegojacomel/my-sweet-boilerplate/blob/master/src/components/ListUsers/ListUsers.js), ex: buscar algum dado, adicionar usuário
 
 2. Criar o [método](https://github.com/diegojacomel/my-sweet-boilerplate/blob/master/src/components/ListUsers/ListUsers.js) e dispara-lo através de um handle, ex: onClick, onChange (fazendo o dispatch)
    ```react
      addUser = (e) => {
          e.preventDefault()
          const { dispatch } = this.props //dispatch
          dispatch({
              type: 'ADD_USER_REQUEST',
              payload: {
                  user: {
                      email: 'dicrocs@amil.com',
                      name: 'Dicrocs'
                  }
              }
          })
      }

      render(){
        return {
        .
        .
        .
           <Button onClick={this.addUser}> // chamar o metodo addUser
            Add User
           </Button>
        }
      }  
    ```     
    
  3. [Importar](https://github.com/diegojacomel/my-sweet-boilerplate/blob/master/src/components/ListUsers/ListUsers.js) o react-redux connect **import { connect } from 'react-redux'**

  4. Mapear o estado do [componente](https://github.com/diegojacomel/my-sweet-boilerplate/blob/master/src/components/ListUsers/ListUsers.js)
      ```react
        function mapStateToProps(state) {
          return {
            users: state.users
          }
        }      
       ```
      
  5. Fazer o connect no [componente](https://github.com/diegojacomel/my-sweet-boilerplate/blob/master/src/components/ListUsers/ListUsers.js)
       ```react
        export default connect(mapStateToProps)(ListUsers)
       ```

  6. Criar uma função no [service](src/services/users.js)
      ```react
        static getUsers() {
          return Api.get('/users');
        }
       ```

  7. Criação do [reducer](src/redux/reducers/users.js)
     ```react
      case 'FETCH_USERS_REQUEST':
        return {
          ...state,
          users: {
            ...state.users,
            isLoading: true
          }
        }
       ```

  8. Criar um [effect](https://github.com/diegojacomel/my-sweet-boilerplate/blob/master/src/redux/effects/users/sagas.js) do saga
      ```react
          function* addUser(action) {
              try {
                  const { user } = action.payload;
                  const myUser = yield call(UsersService.postUser, user);

                  yield put({ type: "ADD_USER_SUCCESS", user: myUser.data })
              } catch (e) {
                  yield put({ type: "ADD_USER_FAILURE", message: e.message })
              }
            }

            // here we can pass an array of sagas to export to the rootSagas
            export const userSagas = [
                takeEvery("ADD_USER_REQUEST", addUser),
                .
                .
                .
                any new function goes here
            ];

      ```
  
  9. Fazer o loop do objeto retornado através de um método no [componente](https://github.com/diegojacomel/my-sweet-boilerplate/blob/master/src/components/ListUsers/ListUsers.js) (os dados serão retornados nas props do componente)
      ```react
      renderUsers = () => {
            const { users } = this.props; // mesma coisa que const user = this.props.user, pega os dados do redux nas props com o método                                           // mapStateToProps
            if (users.users.isLoading) {
                return <tr><td>Loading...</td></tr>
            }

            return users.users.items.map((val, index) => {
                return (
                    <tr key={index}>
                        <td>{val.name}</td>
                        <td>{val.email}</td>
                        {/* <td>{val.phone}</td>
                        <td>{val.website}</td>
                        <td>{val.company.name}</td> */}
                    </tr>
                )
            });
        }
      ```
 10. Pronto