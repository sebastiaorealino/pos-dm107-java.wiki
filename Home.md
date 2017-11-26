Documentation for Java Project (dm107 project)

## Welcome to the pos-dm107 wiki!
### Slim project documentation:
### Basic Auth
| username       |      password    | 
| ------------- |:-------------:| 
| admin     | admin |
### /entrega
| POST        |  /entrega         | 
| ------------- |:-------------:| 
| Required fields        |  client_id,num_pedido  | 
| Response ok:     | Entrega criada com sucesso! |

**Body:**
```
{
	"num_pedido": "8",
	"recebedor_nome": "1212312",
	"recebedor_cpf": "1231233123",
	"client_id": "5",
	"data_entrega": "10/11/2017"
}
```

### /entrega
| GET        |  /entrega         | 
| queryParam |  numPedido         | 
| ------------- |:-------------:| 
| id     | id to change |
| Response ok:     | Status 200 |


| POST        |  /entrega         | 
| ------------- |:-------------:| 
| Required fields        |  client_id,num_pedido  | 
| Response ok:     | Entrega criada com sucesso! |

**Body:**
```
{
	"num_pedido": "5",
	"recebedor_nome": "1212312",
	"recebedor_cpf": "1231233123",
	"client_id": "5",
	"data_entrega": "10/11/2017"
}
```
