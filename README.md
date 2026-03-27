import threading
import time
import random
from queue import Queue

class BracoRobotico(threading.Thread):
    def __init__(self, id_braco, fila_tarefas):
        super().__init__()
        self.id_braco = id_braco
        self.fila_tarefas = fila_tarefas
        self.posicao_atual = {"X": 0, "Y": 0, "Z": 0}
        self.rodando = True

    def mover_para(self, coordenadas):
        """Simula o movimento dos eixos para uma coordenada específica."""
        print(f"[Braço {self.id_braco}] Movendo de {self.posicao_atual} para {coordenadas}...")
        # Simulação de tempo de deslocamento físico
        time.sleep(random.uniform(0.5, 1.5)) 
        self.posicao_atual = coordenadas
        print(f"[Braço {self.id_braco}] Destino alcançado: {self.posicao_atual}")

    def executar_acao(self, acao):
        """Simula uma tarefa (solda, pintura, estamparia, etc)."""
        print(f"[Braço {self.id_braco}] Executando: {acao}")
        time.sleep(1)

    def run(self):
        while self.rodando:
            if not self.fila_tarefas.empty():
                tarefa = self.fila_tarefas.get()
                if tarefa == "STOP":
                    break
                
                # Execução da sequência sincronizada
                self.mover_para(tarefa['coord'])
                self.executar_acao(tarefa['acao'])
                
                print(f"[Braço {self.id_braco}] Tarefa concluída. Aguardando próximo ciclo.")
                self.fila_tarefas.task_done()
            time.sleep(0.1)

class ControladorCentral:
    def __init__(self, num_bracos=6):
        self.filas = [Queue() for _ in range(num_bracos)]
        self.bracos = [BracoRobotico(i+1, self.filas[i]) for i in range(num_bracos)]

    def iniciar_sistema(self):
        print("--- Iniciando Sincronia dos 6 Braços ---")
        for braco in self.bracos:
            braco.start()

    def enviar_ciclo_sincronizado(self, comando_geral):
        """Envia uma tarefa diferente para cada braço ao mesmo tempo."""
        print(f"\n--- Novo Ciclo de Produção: {comando_geral} ---")
        for i in range(len(self.bracos)):
            # Define coordenadas variadas para evitar colisão simulada
            tarefa = {
                'coord': {"X": random.randint(10, 50), "Y": random.randint(10, 50), "Z": 10},
                'acao': comando_geral
            }
            self.filas[i].put(tarefa)

        # Bloqueia o controlador até que todos os braços terminem a tarefa atual
        for f in self.filas:
            f.join()
        print("--- Ciclo finalizado com sucesso em todos os braços ---\n")

    def desligar(self):
        for i in range(len(self.bracos)):
            self.filas[i].put("STOP")
        for braco in self.bracos:
            braco.join()
        print("Sistema desligado com segurança.")

# --- Execução Principal ---
if __name__ == "__main__":
    controlador = ControladorCentral(num_bracos=6)
    controlador.iniciar_sistema()

    try:
        # Exemplo de 3 ciclos de trabalho sincronizados
        tarefas_fabrica = ["Pick & Place", "Inspeção de Qualidade", "Montagem Final"]
        
        for tarefa in tarefas_fabrica:
            controlador.enviar_ciclo_sincronizado(tarefa)
            time.sleep(1)

    except KeyboardInterrupt:
        print("\nInterrupção manual detectada.")
    
    finally:
        controlador.desligar()
