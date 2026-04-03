# 🤖 Learning ROS 2

Projeto de estudo utilizando **ROS 2 Humble** no **Ubuntu 22.04**, com exemplos em C++ e Python.

---

## 📦 Estrutura do Projeto

```bash
ros2_ws/
 ├── src/
 │    ├── my_cpp_pkg/
 │    └── my_py_pkg/
 ├── build/
 ├── install/
 └── log/
```

---

## ⚙️ Requisitos

* Ubuntu 22.04
* ROS 2 Humble
* Python 3
* colcon

---

## 🚀 Como usar

### 1. Clonar o repositório

```bash
git clone https://github.com/sandrocitroen01/Learning-ROS-2.git
cd Learning-ROS-2
```

---

### 2. Build do projeto

```bash
colcon build
```

---

### 3. Configurar ambiente

```bash
source install/setup.bash
```

---

### 4. Rodar os nós

#### ▶️ Python

```bash
ros2 run my_py_pkg my_first_node
```

#### ▶️ C++

```bash
ros2 run my_cpp_pkg <nome_do_node>
```

---

## 🧪 Testes

```bash
colcon test
colcon test-result --verbose
```

---

## 📚 Conteúdo

* ✔ Criação de pacotes ROS 2 (Python e C++)
* ✔ Nós (nodes)
* ✔ Estrutura de workspace
* ✔ Integração com Git

---

## 🛠️ Boas práticas

* Não subir `build/`, `install/`, `log/`
* Sempre rodar `colcon build` antes do commit
* Usar `.gitignore`

---

## 🔄 Atualizações

Para atualizar o projeto:

```bash
git pull
```

---

## 👨‍💻 Autor

Professor Lex Luthor

---

## ⭐ Contribuição

Sinta-se livre para abrir issues ou contribuir!

---

## 📄 Licença

Este projeto é apenas para fins de estudo.
