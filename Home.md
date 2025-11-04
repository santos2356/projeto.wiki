Welcome to the projeto wiki!
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Poppins", sans-serif;
}

body {
  background-color: #fff8f0;
  color: #333;
}

header {
  background-color: #d35400;
  color: white;
  text-align: center;
  padding: 1.5rem 0;
}

main {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-around;
  margin: 2rem;
}

#menu, #carrinho {
  background-color: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 5px rgba(0,0,0,0.2);
  padding: 1.5rem;
  width: 45%;
  min-width: 320px;
}

h2 {
  margin-bottom: 1rem;
  color: #d35400;
  text-align: center;
}

.menu-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-around;
  gap: 1rem;
}

.prato {
  background-color: #f9f9f9;
  border: 1px solid #ddd;
  border-radius: 10px;
  padding: 1rem;
  width: 200px;
  text-align: center;
  transition: transform 0.2s ease;
}

.prato:hover {
  transform: scale(1.05);
}

.prato img {
  width: 100%;
  border-radius: 10px;
}

.prato button {
  background-color: #d35400;
  color: white;
  border: none;
  padding: 0.5rem 1rem;
  border-radius: 5px;
  margin-top: 0.5rem;
  cursor: pointer;
}

#carrinho ul {
  list-style: none;
  margin-bottom: 1rem;
}

#carrinho li {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
  border-bottom: 1px solid #ddd;
  padding-bottom: 0.3rem;
}

#finalizar-pedido {
  background-color: #27ae60;
  color: white;
  border: none;
  padding: 0.8rem;
  width: 100%;
  border-radius: 8px;
  cursor: pointer;
  font-size: 1rem;
}

footer {
  text-align: center;
  padding: 1rem;
  background-color: #d35400;
  color: white;
  margin-top: 2rem;
}