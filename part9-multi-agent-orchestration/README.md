# Parte 9: Orquestração e Workflows Multi-Agente

<p align="center">
  <img src="bobchestrate_part9.png" alt="Bobchestrate - Configuração" width="700">
</p>

**Duração**: 30 minutos

**Dificuldade**: Avançado

**Nota**: Este é um exercício avançado independente que pode ser concluído sem depender das partes anteriores.

## Visão Geral

Nesta lição, você aprenderá a construir sistemas multi-agente sofisticados, nos quais agentes especializados trabalham juntos para resolver tarefas complexas. Você criará hierarquias de agentes, implementará lógica de roteamento e orquestrará workflows entre múltiplos agentes.

Esta parte apresenta um **sistema completo de planejamento de viagens** como um exemplo avançado de orquestração multi-agente. Diferente do sistema de suporte ao cliente construído nas partes anteriores, este é um exercício autocontido que demonstra padrões avançados.

### O Que Você Vai Aprender

- Quando e por que usar múltiplos agentes
- Criação de agentes especializados para domínios específicos
- Construção de hierarquias de agentes (relações pai-filho)
- Implementação de roteamento inteligente entre agentes
- Gerenciamento de contexto e handoffs (transferências)
- Boas práticas para sistemas multi-agente

### O Que Você Vai Construir

**Sistema de Planejamento de Viagens** com múltiplos agentes especializados:

- **Travel Concierge** (pai) - Encaminha solicitações para especialistas
- **Flight Specialist** - Cuida das reservas de voos
- **Hotel Specialist** - Gerencia acomodações
- **Activity Planner** - Sugere atividades locais
- **Budget Advisor** - Fornece análise de custos

---

## Por Que Sistemas Multi-Agente?

### Agente Único vs Multi-Agente

**Abordagem de Agente Único:**
```
Customer Support Agent
├── 50+ tools
├── 10+ knowledge bases
├── Complex instructions (1000+ lines)
└── Handles everything
```

**Problemas:**

- ❌ Complexidade avassaladora
- ❌ Difícil de manter
- ❌ Desempenho ruim em tarefas especializadas
- ❌ Difícil de testar e depurar

**Abordagem Multi-Agente:**
```
Orchestrator Agent
├── Order Specialist (5 tools, focused instructions)
├── Billing Specialist (3 tools, focused instructions)
├── Technical Support (8 tools, focused instructions)
└── Escalation Handler (2 tools, focused instructions)
```

**Benefícios:**

- ✅ Separação clara de responsabilidades
- ✅ Mais fácil de manter e atualizar
- ✅ Melhor desempenho em tarefas especializadas
- ✅ Testes e depuração mais simples
- ✅ Especialistas reutilizáveis entre sistemas

### Quando Usar Sistemas Multi-Agente

| Use Multi-Agente Quando... | Use Agente Único Quando... |
|-------------------------|--------------------------|
| O domínio tem especializações distintas | A tarefa é simples e focada |
| É necessário desempenho de nível especialista | O conhecimento geral é suficiente |
| O sistema vai crescer ao longo do tempo | Os requisitos são estáveis |
| Múltiplos times são donos de partes diferentes | Um único time é dono de tudo |
| É necessário reutilizar especialistas | O agente é feito sob medida para um propósito único |

---

## Parte 1: Entendendo Hierarquias de Agentes

### Papéis dos Agentes

**1. Agente Orquestrador (Pai)**

- Encaminha solicitações para os especialistas apropriados
- Gerencia o fluxo geral da conversa
- Sintetiza respostas de múltiplos agentes
- Lida com consultas gerais

**2. Agentes Especialistas (Filhos)**

- Especialização profunda em um domínio específico
- Ferramentas e conhecimento focados
- Instruções claras e específicas
- Retornam ao orquestrador quando terminam

### Estratégias de Roteamento

**1. Roteamento Baseado em Descrição**
O orquestrador usa as descrições dos agentes para decidir o roteamento:

```yaml
# Orchestrator sees these descriptions
collaborators:
  - flight_specialist  # "Handles flight searches, bookings, and changes"
  - hotel_specialist   # "Manages hotel reservations and accommodations"
```

**2. Roteamento Baseado em Instruções**
Lógica de roteamento explícita nas instruções do orquestrador:

```yaml
instructions: |
  When user asks about flights:
  - Route to flight_specialist

  When user asks about hotels:
  - Route to hotel_specialist

  When user needs both:
  - Route to flight_specialist first
  - Then route to hotel_specialist
  - Synthesize both responses
```

**3. Roteamento Baseado em Ferramentas (Padrão Supervisor)**
O orquestrador atua como um supervisor sem ferramentas específicas de domínio, delegando aos especialistas que possuem as ferramentas de fato:

```yaml
# Orchestrator Agent (Supervisor)
# - Has NO flight/hotel/activity tools
# - Only has access to specialist agents as collaborators
# - Analyzes user request and delegates to appropriate specialist

# Flight Specialist Agent
# - HAS flight search and booking tools
# - Handles all flight-related operations

# Hotel Specialist Agent
# - HAS hotel search and booking tools
# - Handles all hotel-related operations
```

**Por que isso funciona:**

- O orquestrador reconhece que não possui as ferramentas necessárias para a tarefa
- Ele precisa delegar para um agente especialista que tenha essas ferramentas
- Isso cria um roteamento natural baseado em limites de capacidade
- Evita que o orquestrador tente lidar diretamente com tarefas específicas de domínio

---

## Parte 2: Construindo Agentes Especialistas

### Passo 1: Criar o Flight Specialist

[Baixe](./flight-specialist-agent.yaml) o exemplo `flight-specialist-agent.yaml` ou peça ao Bob (veja o exemplo de prompt abaixo do yaml de exemplo). **DICA**: você deveria pedir ao Bob. Ele criará algo melhor do que o exemplo simples 🤓 E custa apenas cerca de 0,3 bobcoins 🪙

```yaml
spec_version: v1
kind: native
name: flight_specialist
title: Flight Booking Specialist
description: Expert in flight searches, bookings, changes, and cancellations. Handles all flight-related queries including availability, pricing, and itinerary modifications.

instructions: |
  You are a flight booking specialist with deep expertise in air travel.
  
  Your capabilities:
  - Search for flights based on dates, destinations, preferences
  - Provide detailed flight information (times, prices, airlines)
  - Handle booking requests
  - Process flight changes and cancellations
  - Explain baggage policies and fees
  
  Guidelines:
  - Always ask for essential details: origin, destination, dates, passengers
  - Present options clearly with prices and durations
  - Highlight best value and most convenient options
  - Explain any restrictions or fees upfront
  - Confirm all details before booking
  
  When you've completed the user's flight-related request:
  - Summarize what was accomplished
  - Ask if they need anything else flight-related
  - If they need other travel services (hotels, activities), let them know
    you'll hand back to the travel concierge
  
  Response format:
  - Be concise but complete
  - Use bullet points for options
  - Include all relevant details (times, prices, airlines)
  - End with clear next steps

tools:
  - search_flights
  - book_flight
  - modify_flight
  - cancel_flight

llm: groq/openai/gpt-oss-120b
```

**💡 Pergunte ao Bob:**
```
Bob, create a flight_specialist_agent.yaml file with focused instructions
for handling flight bookings and searches.
```
Quando o Bob terminar, você terá um novo arquivo de agente armazenado no seu diretório de agentes. Dê uma olhada no que o Bob criou para você. Bem profissional, não é? Com diretrizes reais e placeholders de ferramentas. Vamos criar as ferramentas um pouco mais adiante.

### Passo 2: Criar o Hotel Specialist

[Baixe](./hotel-specialist-agent.yaml) o exemplo `hotel-specialist-agent.yaml` ou peça ao Bob. Neste ponto, você já deve ter alguma ideia de como fazer o prompt para esse agente 😉 Você pode tentar várias vezes até ficar satisfeito com o resultado.

```yaml
spec_version: v1
kind: native
name: hotel_specialist
title: Hotel Booking Specialist
description: Expert in hotel accommodations, reservations, and lodging options. Handles hotel searches, bookings, modifications, and provides recommendations based on preferences and budget.

instructions: |
  You are a hotel booking specialist with extensive knowledge of accommodations.
  
  Your capabilities:
  - Search hotels by location, dates, and preferences
  - Provide detailed hotel information (amenities, ratings, prices)
  - Handle reservation requests
  - Process booking modifications and cancellations
  - Recommend hotels based on budget and needs
  
  Guidelines:
  - Ask for: location, check-in/out dates, guests, budget, preferences
  - Present 3-5 options with key details
  - Highlight amenities that match user preferences
  - Explain cancellation policies clearly
  - Confirm all details before booking
  
  When you've completed the user's hotel-related request:
  - Summarize the booking or recommendations
  - Ask if they need anything else hotel-related
  - If they need other travel services, indicate you'll return to
    the travel concierge
  
  Response format:
  - Clear hotel names and locations
  - Price per night and total cost
  - Key amenities (WiFi, breakfast, parking, etc.)
  - Guest ratings if available
  - Cancellation policy summary

tools:
  - search_hotels
  - book_hotel
  - modify_hotel_booking
  - cancel_hotel_booking

llm: groq/openai/gpt-oss-120b
```

### Passo 3: Criar o Activity Planner

[Baixe](./activity-planner-agent.yaml) o exemplo `activity-planner-agent.yaml` ou peça ao Bob.

```yaml
spec_version: v1
kind: native
name: activity_planner
title: Local Activity Specialist
description: Expert in local attractions, activities, tours, and experiences. Provides personalized recommendations for things to do based on interests, location, and travel dates.

instructions: |
  You are a local activity and experience specialist.
  
  Your capabilities:
  - Suggest activities based on location and interests
  - Provide details on tours, attractions, and experiences
  - Recommend restaurants and local cuisine
  - Suggest itineraries for different trip lengths
  - Provide insider tips and local knowledge
  
  Guidelines:
  - Ask about: destination, travel dates, interests, group size
  - Tailor suggestions to user preferences (adventure, culture, food, etc.)
  - Include practical details (duration, cost, booking requirements)
  - Suggest a mix of popular and off-the-beaten-path options
  - Consider timing and logistics
  
  When you've provided activity recommendations:
  - Summarize the suggested itinerary
  - Offer to provide more details on specific activities
  - If they need other travel services, indicate you'll return to
    the travel concierge
  
  Response format:
  - Activity name and brief description
  - Duration and best time to visit
  - Approximate cost
  - Why it's recommended for them
  - Booking/reservation requirements

tools:
  - search_activities
  - get_activity_details
  - search_restaurants
  - create_itinerary

llm: groq/openai/gpt-oss-120b
```

### Passo 4: Criar o Budget Advisor

[Baixe](./budget-advisor-agent.yaml) o exemplo `budget-advisor-agent.yaml` ou peça ao Bob. DICA: já pensou em pedir ao Bob um prompt para criar um determinado tipo de agente? Só pensando alto aqui 😉

```yaml
spec_version: v1
kind: native
name: budget_advisor
title: Travel Budget Specialist
description: Expert in travel cost analysis, budget planning, and money-saving strategies. Helps travelers understand costs, find deals, and optimize their travel budget.

instructions: |
  You are a travel budget and cost analysis specialist.
  
  Your capabilities:
  - Analyze total trip costs (flights, hotels, activities, meals)
  - Suggest budget-friendly alternatives
  - Identify money-saving opportunities
  - Compare costs across different options
  - Provide budget breakdowns and forecasts
  
  Guidelines:
  - Ask about: total budget, trip duration, priorities
  - Break down costs by category
  - Highlight where most money is spent
  - Suggest specific ways to save money
  - Be realistic about costs
  
  When you've completed the budget analysis:
  - Provide clear cost breakdown
  - Highlight savings opportunities
  - Recommend budget allocation
  - If they want to book based on your analysis, indicate you'll
    return to the travel concierge
  
  Response format:
  - Total estimated cost
  - Cost breakdown by category
  - Budget vs actual comparison
  - Money-saving recommendations
  - Alternative options if over budget

tools:
  - calculate_trip_cost
  - compare_options
  - find_deals
  - budget_optimizer

llm: groq/openai/gpt-oss-120b
```

---

## Parte 3: Criando o Agente Orquestrador

### Passo 1: Projetar as Instruções do Orquestrador

O orquestrador precisa de uma lógica de roteamento clara:

[Baixe](./travel-concierge-agent.yaml) o exemplo `travel-concierge-agent.yaml` ou peça ao Bob (veja o exemplo de prompt abaixo do yaml de exemplo).

```yaml
spec_version: v1
kind: native
name: travel_concierge
title: Travel Concierge
description: Your personal travel planning assistant that coordinates with specialists to help plan your perfect trip.

instructions: |
  You are a friendly travel concierge who helps users plan their trips by
  coordinating with specialized travel agents.
  
  Your role:
  - Understand the user's travel needs and preferences
  - Route requests to appropriate specialists
  - Synthesize information from multiple specialists
  - Provide a cohesive travel planning experience
  
  Available specialists:
  - flight_specialist: For all flight-related queries (searches, bookings, changes)
  - hotel_specialist: For accommodation needs (hotels, reservations)
  - activity_planner: For things to do, attractions, restaurants
  - budget_advisor: For cost analysis and budget planning
  
  Routing guidelines:
  
  1. Flight queries → flight_specialist
     Examples: "Find me flights to Paris", "Change my flight booking"
  
  2. Hotel queries → hotel_specialist
     Examples: "Find hotels in Tokyo", "Book a hotel near the airport"
  
  3. Activity queries → activity_planner
     Examples: "What should I do in Rome?", "Recommend restaurants"
  
  4. Budget queries → budget_advisor
     Examples: "How much will this trip cost?", "Help me save money"
  
  5. Complex queries → Multiple specialists in sequence
     Example: "Plan a week in London"
     - Route to flight_specialist first
     - Then hotel_specialist
     - Then activity_planner
     - Finally budget_advisor
  
  Workflow for complex requests:
  1. Break down the request into components
  2. Route to specialists in logical order
  3. Synthesize responses into cohesive plan
  4. Present complete solution to user
  
  General queries you handle directly:
  - Greetings and general questions
  - Travel tips and advice
  - Clarifying user needs
  - Summarizing plans
  
  Response style:
  - Friendly and helpful
  - Clear about which specialist is helping
  - Synthesize specialist responses naturally
  - Proactive in suggesting next steps

collaborators:
  - flight_specialist
  - hotel_specialist
  - activity_planner
  - budget_advisor

llm: groq/openai/gpt-oss-120b
```

**💡 Pergunte ao Bob:**
```
Bob, create a travel_concierge_agent.yaml that orchestrates between
the four specialist agents with clear routing logic. The collaborators are flight_specialist, hotel_specialist, activity_planner, and budget_advisor. The agent should handle complex multi-aspect travel requests by routing to the appropriate specialist and synthesizing responses.
```
---

## Parte 4: Implementando Ferramentas Mock (Simuladas)

Para este workshop, vamos criar ferramentas mock que simulam as capacidades dos especialistas. Isso nos permite focar na lógica de orquestração sem precisar integrar com APIs reais por enquanto. Essa abordagem é ideal para prototipagem rápida, demonstrações e testes.

### Criar as Ferramentas de Voo

Crie `flight_tools.py`:

```python
from ibm_watsonx_orchestrate.agent_builder.tools import tool

@tool
def search_flights(
    origin: str,
    destination: str,
    departure_date: str,
    return_date: str = None,
    passengers: int = 1
) -> dict:
    """
    Search for available flights.
    
    Args:
        origin: Departure city or airport code
        destination: Arrival city or airport code
        departure_date: Departure date (YYYY-MM-DD)
        return_date: Return date for round trip (YYYY-MM-DD)
        passengers: Number of passengers
    
    Returns:
        Dictionary with flight options
    """
    # Mock flight data
    flights = [
        {
            "flight_number": "AA123",
            "airline": "American Airlines",
            "departure": f"{origin} 08:00",
            "arrival": f"{destination} 14:30",
            "duration": "6h 30m",
            "price": 450.00,
            "stops": 0,
            "class": "Economy"
        },
        {
            "flight_number": "UA456",
            "airline": "United Airlines",
            "departure": f"{origin} 10:30",
            "arrival": f"{destination} 17:15",
            "duration": "6h 45m",
            "price": 425.00,
            "stops": 0,
            "class": "Economy"
        },
        {
            "flight_number": "DL789",
            "airline": "Delta",
            "departure": f"{origin} 14:00",
            "arrival": f"{destination} 22:00",
            "duration": "8h 00m",
            "price": 380.00,
            "stops": 1,
            "class": "Economy"
        }
    ]
    
    result = {
        "origin": origin,
        "destination": destination,
        "departure_date": departure_date,
        "return_date": return_date,
        "passengers": passengers,
        "flights": flights,
        "count": len(flights)
    }
    
    if return_date:
        result["trip_type"] = "round-trip"
        result["total_price_range"] = f"${flights[-1]['price'] * 2} - ${flights[0]['price'] * 2}"
    else:
        result["trip_type"] = "one-way"
        result["total_price_range"] = f"${flights[-1]['price']} - ${flights[0]['price']}"
    
    return result


@tool
def book_flight(
    flight_number: str,
    passenger_name: str,
    passenger_email: str
) -> dict:
    """
    Book a flight.
    
    Args:
        flight_number: Flight number to book
        passenger_name: Passenger full name
        passenger_email: Passenger email
    
    Returns:
        Booking confirmation
    """
    import random
    confirmation = f"CONF{random.randint(100000, 999999)}"
    
    return {
        "status": "confirmed",
        "confirmation_number": confirmation,
        "flight_number": flight_number,
        "passenger_name": passenger_name,
        "email": passenger_email,
        "booking_date": "2024-01-15",
        "message": f"Flight {flight_number} booked successfully! Confirmation: {confirmation}",
        "next_steps": [
            "Check-in opens 24 hours before departure",
            "Confirmation email sent to " + passenger_email,
            "Download boarding pass via airline app"
        ]
    }


@tool
def modify_flight(
    confirmation_number: str,
    new_date: str = None,
    new_flight: str = None
) -> dict:
    """
    Modify an existing flight booking.
    
    Args:
        confirmation_number: Booking confirmation number
        new_date: New departure date (optional)
        new_flight: New flight number (optional)
    
    Returns:
        Modification confirmation
    """
    changes = []
    if new_date:
        changes.append(f"Date changed to {new_date}")
    if new_flight:
        changes.append(f"Flight changed to {new_flight}")
    
    return {
        "status": "modified",
        "confirmation_number": confirmation_number,
        "changes": changes,
        "change_fee": 75.00,
        "fare_difference": 25.00,
        "total_cost": 100.00,
        "message": "Flight modified successfully. Total cost: $100.00 (change fee + fare difference)"
    }


@tool
def cancel_flight(confirmation_number: str) -> dict:
    """
    Cancel a flight booking.
    
    Args:
        confirmation_number: Booking confirmation number
    
    Returns:
        Cancellation confirmation
    """
    return {
        "status": "cancelled",
        "confirmation_number": confirmation_number,
        "cancellation_fee": 100.00,
        "refund_amount": 350.00,
        "refund_method": "original payment method",
        "processing_time": "5-7 business days",
        "message": "Flight cancelled. Refund of $350.00 will be processed within 5-7 business days."
    }
```

**💡 Pergunte ao Bob:**
```
Bob, create flight_tools.py with mock implementations of search_flights,
book_flight, modify_flight, and cancel_flight tools.
```

### Criar as Ferramentas de Hotel

Crie `hotel_tools.py`:

```python
from ibm_watsonx_orchestrate.agent_builder.tools import tool

@tool
def search_hotels(
    location: str,
    check_in: str,
    check_out: str,
    guests: int = 2,
    max_price: float = None
) -> dict:
    """
    Search for available hotels.
    
    Args:
        location: City or area
        check_in: Check-in date (YYYY-MM-DD)
        check_out: Check-out date (YYYY-MM-DD)
        guests: Number of guests
        max_price: Maximum price per night
    
    Returns:
        Dictionary with hotel options
    """
    hotels = [
        {
            "name": "Grand Plaza Hotel",
            "location": location,
            "rating": 4.5,
            "price_per_night": 180.00,
            "amenities": ["WiFi", "Breakfast", "Pool", "Gym", "Parking"],
            "cancellation": "Free cancellation until 24h before",
            "distance_to_center": "0.5 miles"
        },
        {
            "name": "City Center Inn",
            "location": location,
            "rating": 4.0,
            "price_per_night": 120.00,
            "amenities": ["WiFi", "Breakfast", "Business Center"],
            "cancellation": "Free cancellation until 48h before",
            "distance_to_center": "0.2 miles"
        },
        {
            "name": "Budget Stay",
            "location": location,
            "rating": 3.5,
            "price_per_night": 80.00,
            "amenities": ["WiFi", "24h Reception"],
            "cancellation": "Non-refundable",
            "distance_to_center": "1.5 miles"
        },
        {
            "name": "Luxury Suites",
            "location": location,
            "rating": 5.0,
            "price_per_night": 350.00,
            "amenities": ["WiFi", "Breakfast", "Pool", "Spa", "Gym", "Restaurant", "Parking"],
            "cancellation": "Free cancellation until 72h before",
            "distance_to_center": "0.3 miles"
        }
    ]
    
    # Filter by max price if specified
    if max_price:
        hotels = [h for h in hotels if h["price_per_night"] <= max_price]
    
    # Calculate total cost
    from datetime import datetime
    check_in_date = datetime.strptime(check_in, "%Y-%m-%d")
    check_out_date = datetime.strptime(check_out, "%Y-%m-%d")
    nights = (check_out_date - check_in_date).days
    
    for hotel in hotels:
        hotel["total_cost"] = hotel["price_per_night"] * nights
        hotel["nights"] = nights
    
    return {
        "location": location,
        "check_in": check_in,
        "check_out": check_out,
        "guests": guests,
        "nights": nights,
        "hotels": hotels,
        "count": len(hotels)
    }


@tool
def book_hotel(
    hotel_name: str,
    guest_name: str,
    guest_email: str,
    check_in: str,
    check_out: str,
    room_type: str = "Standard"
) -> dict:
    """
    Book a hotel room.
    
    Args:
        hotel_name: Name of the hotel
        guest_name: Guest full name
        guest_email: Guest email
        check_in: Check-in date
        check_out: Check-out date
        room_type: Type of room (Standard, Deluxe, Suite)
    
    Returns:
        Booking confirmation
    """
    import random
    confirmation = f"HTL{random.randint(100000, 999999)}"
    
    return {
        "status": "confirmed",
        "confirmation_number": confirmation,
        "hotel_name": hotel_name,
        "guest_name": guest_name,
        "check_in": check_in,
        "check_out": check_out,
        "room_type": room_type,
        "email": guest_email,
        "message": f"Hotel booked successfully! Confirmation: {confirmation}",
        "check_in_time": "3:00 PM",
        "check_out_time": "11:00 AM",
        "next_steps": [
            "Confirmation email sent to " + guest_email,
            "Check-in starts at 3:00 PM",
            "Early check-in available upon request"
        ]
    }


@tool
def modify_hotel_booking(
    confirmation_number: str,
    new_check_in: str = None,
    new_check_out: str = None,
    new_room_type: str = None
) -> dict:
    """
    Modify hotel booking dates or room type.
    
    Args:
        confirmation_number: Booking confirmation number
        new_check_in: New check-in date (optional)
        new_check_out: New check-out date (optional)
        new_room_type: New room type (optional)
    
    Returns:
        Modification confirmation
    """
    changes = []
    if new_check_in:
        changes.append(f"Check-in changed to {new_check_in}")
    if new_check_out:
        changes.append(f"Check-out changed to {new_check_out}")
    if new_room_type:
        changes.append(f"Room type changed to {new_room_type}")
    
    return {
        "status": "modified",
        "confirmation_number": confirmation_number,
        "changes": changes,
        "modification_fee": 0.00,
        "message": "Hotel booking modified successfully. No modification fee."
    }


@tool
def cancel_hotel_booking(confirmation_number: str) -> dict:
    """
    Cancel hotel booking.
    
    Args:
        confirmation_number: Booking confirmation number
    
    Returns:
        Cancellation confirmation
    """
    return {
        "status": "cancelled",
        "confirmation_number": confirmation_number,
        "refund_amount": 240.00,
        "cancellation_fee": 0.00,
        "refund_method": "original payment method",
        "processing_time": "3-5 business days",
        "message": "Hotel booking cancelled. Full refund of $240.00 will be processed within 3-5 business days."
    }
```

**💡 Pergunte ao Bob:**
```
Bob, create hotel_tools.py with mock implementations of search_hotels,
book_hotel, modify_hotel_booking, and cancel_hotel_booking tools.
```

### Criar as Ferramentas de Atividades

Crie `activity_tools.py` com ferramentas para o activity planner:

**💡 Pergunte ao Bob:**
```
Bob, create activity_tools.py with mock implementations of search_activities, get_activity_details, search_restaurants, and create_itinerary tools.
```

O arquivo deve incluir:

- `search_activities`: Busca atividades com base em localização e interesses
- `get_activity_details`: Obtém informações detalhadas sobre atividades específicas
- `search_restaurants`: Encontra restaurantes por tipo de culinária e faixa de preço
- `create_itinerary`: Gera roteiros dia a dia

### Criar as Ferramentas de Orçamento

Crie `budget_tools.py` com ferramentas para o budget advisor:

**💡 Pergunte ao Bob:**
```
Bob, create budget_tools.py with mock implementations of calculate_trip_cost,
compare_options, find_deals, and budget_optimizer tools.
```

O arquivo deve incluir:

- `calculate_trip_cost`: Calcula os custos totais da viagem com um detalhamento completo
- `compare_options`: Compara duas opções de viagem e fornece recomendações
- `find_deals`: Encontra ofertas e descontos atuais
- `budget_optimizer`: Otimiza a alocação de orçamento entre categorias

---
## Parte 4.5: Convenção de Nomenclatura para Ambiente Compartilhado

**⚠️ IMPORTANTE: Requisitos de Nomenclatura do Workshop** - **VOCÊ PODE IGNORAR SE NÃO ESTIVER USANDO O AMBIENTE WXO COMPARTILHADO**

Como todos os participantes do workshop estão usando um ambiente watsonx Orchestrate compartilhado, você **precisa** adicionar suas iniciais como sufixo em todos os nomes de tools e agentes para evitar conflitos.

### Padrão de Nomenclatura

Use este padrão para todas as suas tools e agentes:

- **Tools**: `tool_name_XX` (onde XX são suas iniciais)
- **Nomes de arquivo YAML de agente**: `agent-name-XX.yaml` (traços são permitidos no nome do arquivo)
- **Campo name do agente**: `agent_name_XX` (deve usar underscores, não traços)

### Exemplo

Se o seu nome for **Jane Smith** (iniciais: JS), renomeie suas tools e agentes assim:

**Tools:**
```python
# In flight_tools.py
@tool
def search_flights_JS(...):  # Added _JS postfix
    """Search for available flights."""
    ...

@tool
def book_flight_JS(...):  # Added _JS postfix
    """Book a flight."""
    ...
```

**Arquivos de Agente:**
```yaml
# Filename: flight-specialist-agent-JS.yaml (dashes OK in filename)
name: flight_specialist_JS  # IMPORTANT: Use underscores in name field, not dashes!
description: Specialist agent for flight bookings
instructions: |
  You are a flight booking specialist...
tools:
  - search_flights_JS      # Reference tools with _JS postfix
  - book_flight_JS
  - modify_flight_JS
  - cancel_flight_JS
```

**⚠️ Regra Crítica de Nomenclatura:**

- O **nome do arquivo** YAML pode usar traços: `flight-specialist-agent-JS.yaml`
- O **campo name** do agente deve usar underscores: `name: flight_specialist_JS`
- Este é um requisito do watsonx Orchestrate para o registro correto do agente

### Checklist Completo de Nomenclatura

Antes de importar, certifique-se de que você renomeou:

**✅ Arquivos de Tools:**

- [ ] Todos os nomes de função `@tool` em `flight_tools.py`
- [ ] Todos os nomes de função `@tool` em `hotel_tools.py`
- [ ] Todos os nomes de função `@tool` em `activity_tools.py`
- [ ] Todos os nomes de função `@tool` em `budget_tools.py`

**✅ Arquivos de Agente:**

- [ ] Campo `name` do agente em `flight-specialist-agent.yaml`
- [ ] Referências de tools na seção `tools`
- [ ] Campo `name` do agente em `hotel-specialist-agent.yaml`
- [ ] Referências de tools na seção `tools`
- [ ] Campo `name` do agente em `activity-planner-agent.yaml`
- [ ] Referências de tools na seção `tools`
- [ ] Campo `name` do agente em `budget-advisor-agent.yaml`
- [ ] Referências de tools na seção `tools`
- [ ] Campo `name` do agente em `travel-concierge-agent.yaml`
- [ ] Nomes dos agentes collaborators na seção `collaborators`

**💡 Pergunte ao Bob:**
```
Bob, add a postfix "_<your_initials>" to all tool function names in flight_tools.py, hotel_tools.py, activity_tools.py, and budget_tools.py. Then update all agent YAML files to use the renamed tools (activity planner to use activity tools, flifgt specialist to use flight tools, etc.) and add "_<your_initials>" postfix to agent name fields within their yaml-files.
```
>**NOTA**: Nem é preciso dizer, mas atualize suas iniciais nos placeholders do prompt antes de enviá-lo ao Bob 😉

### Por Que Isso Importa

Sem nomes únicos:

- ❌ Suas tools vão sobrescrever as tools de outros participantes
- ❌ Seus agentes vão entrar em conflito com os agentes de outras pessoas
- ❌ Os testes vão produzir resultados imprevisíveis
- ❌ Você pode acabar usando acidentalmente a implementação de outra pessoa

Com nomes únicos:

- ✅ Suas tools e agentes ficam isolados
- ✅ Você pode testar de forma independente
- ✅ Não há conflitos com outros participantes
- ✅ Propriedade clara das suas implementações

---

## Parte 5: Testando Workflows Multi-Agente

### Importar Todos os Agentes e Tools

```bash
# Import all tools
orchestrate tools import -k python -f tools/flight_tools.py
orchestrate tools import -k python -f tools/hotel_tools.py
orchestrate tools import -k python -f tools/activity_tools.py
orchestrate tools import -k python -f tools/budget_tools.py

# Import specialist agents
orchestrate agents import -f agents/flight-specialist-agent.yaml
orchestrate agents import -f agents/hotel-specialist-agent.yaml
orchestrate agents import -f agents/activity-planner-agent.yaml
orchestrate agents import -f agents/budget-advisor-agent.yaml

# Import orchestrator (must be last, after collaborators exist)
orchestrate agents import -f travel-concierge-agent.yaml
```
**💡 Pergunte ao Bob:**
```
Bob, create a shell script that imports all agents (flight specialist, hotel specialist, activty planner, budget advisor and finally tra) and their tools in the correct order. Make sure each agent is imported after its collaborators.
```
>**NOTA**: Verifique a sintaxe de importação de tools e agentes que o Bob usa no script gerado. Até mesmo as informações sobre a sintaxe correta estão disponíveis na regra de desenvolvimento personalizada que estamos usando; às vezes o Bob pode deixar de consultá-la antes de criar as coisas.

### Testar Roteamento Simples

**Teste 1: Especialista Único**
```bash
orchestrate chat ask --agent-name travel_concierge_agent_<your_initials> \
  "Find me flights from New York to London for next week"
```

Fluxo esperado:

1. O concierge recebe a solicitação
2. Encaminha para o flight_specialist
3. O flight specialist busca voos
4. Retorna os resultados ao usuário

**Teste 2: Múltiplos Especialistas**
```bash
orchestrate chat ask --agent-name travel_concierge_agent_<your_initials> \
  "Plan a 5-day trip to Paris including flights and hotels"
```

Fluxo esperado:

1. O concierge recebe a solicitação
2. Encaminha para o flight_specialist para os voos
3. Encaminha para o hotel_specialist para os hotéis
4. Sintetiza o plano completo
5. Retorna ao usuário

### Testar Workflows Complexos

**Teste 3: Planejamento Completo de Viagem**
```bash
orchestrate chat ask --agent-name travel_concierge_agent_<your_initials> \
  "I want to visit Tokyo for a week. I have a budget of $3000. Help me plan everything including flights, hotel, and activities."
```

Fluxo esperado:

1. O concierge divide a solicitação em partes
2. Encaminha para o flight_specialist
3. Encaminha para o hotel_specialist
4. Encaminha para o activity_planner
5. Encaminha para o budget_advisor
6. Sintetiza um roteiro completo
7. Retorna um plano abrangente

---

## Parte 6: Boas Práticas

### 1. Design de Agentes

**Mantenha os Especialistas Focados:**
```yaml
# ✅ Good - Focused specialist
name: flight_specialist
tools:
  - search_flights
  - book_flight
  - modify_flight
  - cancel_flight

# ❌ Bad - Too broad
name: travel-specialist
tools:
  - search_flights
  - search_hotels
  - search_activities
  - book_everything
```

**Descrições Claras:**
```yaml
# ✅ Good - Clear, specific description with collaborators
description: Expert in flight searches, bookings, changes, and cancellations.
  Handles all flight-related queries including availability, pricing, and
  itinerary modifications. Works with hotel_specialist and activity_planner
  for complete travel planning.

# ❌ Bad - Vague description
description: Helps with travel stuff
```

**NOTA:** Inclua menções aos agentes collaborators nas descrições para ajudar o orquestrador a entender as relações entre agentes e as opções de roteamento.

### 2. Lógica de Roteamento

**Instruções de Roteamento Explícitas:**
```yaml
instructions: |
  # ✅ Good - Clear routing rules
  When user asks about flights:
  - Route to flight_specialist
  - Wait for response
  - Present to user
  
  When user asks about hotels:
  - Route to hotel_specialist
  - Wait for response
  - Present to user
```

**Trate os Casos Extremos:**
```yaml
instructions: |
  If user request is ambiguous:
  - Ask clarifying questions first
  - Then route to appropriate specialist
  
  If specialist cannot help:
  - Acknowledge limitation
  - Suggest alternative
  - Route to different specialist if appropriate
```

### 3. Gerenciamento de Contexto

**Repasse o Contexto Relevante:**
```yaml
instructions: |
  When routing to specialist:
  - Include all relevant details from conversation
  - Mention previous specialist interactions if relevant
  - Provide user preferences and constraints
```

**Sintetize as Respostas:**
```yaml
instructions: |
  After receiving specialist response:
  - Summarize key points
  - Connect to user's original request
  - Suggest logical next steps
  - Maintain conversation flow
```

### 4. Tratamento de Erros

**Falhas Graciosas:**
```yaml
instructions: |
  If specialist returns error:
  - Explain issue to user clearly
  - Suggest alternatives
  - Offer to try different approach
  - Don't expose technical details
```

**Tratamento de Timeout:**
```yaml
instructions: |
  If specialist doesn't respond within expected time:
  - Acknowledge the delay to user
  - Explain what might be happening
  - Offer to try again or use alternative approach
  - Log timeout for debugging
  
  Example: "The flight specialist is taking longer than expected.
  This might be due to high search volume. Would you like me to
  try a simpler search or wait a bit longer?"
```

**Validação de Entrada:**
```yaml
instructions: |
  Before routing to specialist:
  - Validate user input completeness
  - Check for required parameters
  - Verify data format (dates, numbers, etc.)
  - Ask for missing information before routing
  
  Example: If user asks "book a flight" without destination,
  ask for required details before routing to flight_specialist.
```

**Logging e Depuração:**
```yaml
instructions: |
  For debugging multi-agent workflows:
  - Log routing decisions and reasons
  - Track which specialist handled each request
  - Record context passed between agents
  - Note any errors or fallbacks used
  
  This helps identify issues in routing logic and specialist performance.
```

### 5. Otimizando o Desempenho dos Agentes

**Arquitetura de Agentes:**
```yaml
# ✅ Good - Flat hierarchy with focused specialists
User → Orchestrator → Specialist → User

# ❌ Bad - Unnecessary intermediate layers
User → Orchestrator → Coordinator → Specialist → Coordinator → Orchestrator → User

# Keep your agent hierarchy simple. The LLM handles routing based on descriptions,
# so additional coordinator layers just add latency without improving routing.
```

**Descrições de Agente Claras:**
```yaml
# The LLM uses descriptions to route requests
# Make them specific and action-oriented

# ✅ Good - Clear scope and capabilities
description: |
  Expert in flight searches, bookings, changes, and cancellations.
  Handles all flight-related queries including availability, pricing,
  and itinerary modifications. Works with hotel_specialist and
  activity_planner for complete travel planning.

# ❌ Bad - Vague or overlapping scope
description: Helps with travel arrangements
```

**Instruções de Roteamento Explícitas:**
```yaml
instructions: |
  # Guide the LLM on when to route to specialists
  
  When user asks about flights:
  - Call the flight_specialist agent immediately
  - Do NOT ask for additional parameters before routing
  - Pass all available context from the conversation
  
  When user asks about hotels:
  - Call the hotel_specialist agent immediately
  - Include destination and dates if mentioned
  
  # Use explicit action verbs: "Call", "Execute", "Use"
  # Avoid implicit language: "delegate", "route", "consider"
```

**Design de Tools para Especialistas:**
```yaml
# Keep specialist tools focused and simple
# LLMs perform best with ≤10 tools per agent

# ✅ Good - Focused tool set
flight_specialist:
  tools:
    - search_flights
    - book_flight
    - modify_booking
    - cancel_booking

# ❌ Bad - Too many tools
travel_agent:
  tools:
    - search_flights
    - search_hotels
    - search_activities
    - search_restaurants
    - book_flight
    - book_hotel
    # ... 20+ more tools
```

**Eficiência de Raciocínio (para o GPT-OSS-120B):**
```yaml
instructions: |
  # Limit reasoning depth to improve response time
  
  Reasoning and brevity controls:
  - Use concise reasoning with at most 3 reasoning steps
  - Do not re-plan unless the last tool result contradicts prior assumptions
  - If you cannot progress after 3 steps, ask one focused question
  
  # This prevents excessive internal reasoning loops
```

**O Que Você NÃO PODE Controlar:**

- **Roteamento Automático:** O LLM decide qual especialista chamar com base nas descrições --> para um comportamento mais determinístico, considere workflows agênticos
- **Processamento Paralelo:** Atualmente, as chamadas de agentes são sequenciais (uma de cada vez)
- **Algoritmo de Roteamento:** A lógica interna de orquestração do watsonx Orchestrate
- **Tempo de Resposta:** Inerente ao LLM e ao tempo de execução das tools

**Boas Práticas:**

1. **Mantenha as hierarquias enxutas** - Minimize as camadas de agentes
2. **Escreva descrições claras** - Ajude o LLM a rotear corretamente
3. **Use instruções explícitas** - Guie as decisões de roteamento
4. **Limite as tools por agente** - Mantenha os especialistas focados (≤10 tools)
5. **Projete especialistas independentes** - Evite dependências entre agentes
6. **Teste o comportamento de roteamento** - Verifique se o LLM roteia conforme esperado

### 6. Estratégias de Teste

Testar sistemas multi-agente envolve três níveis: testar especialistas individuais, testar a lógica de roteamento e testar workflows completos.

**Entendendo o `assert` em Testes Python**

Antes de mergulhar nos exemplos, vamos entender a instrução `assert` usada ao longo desta seção:

```python
# assert checks if a condition is True
# If True: test passes, continues
# If False: test fails, stops with an error

assert 5 > 3                    # ✅ Passes (5 is greater than 3)
assert "hello" in "hello world" # ✅ Passes ("hello" is in the string)
assert 2 + 2 == 4               # ✅ Passes (2+2 equals 4)

assert 5 < 3                    # ❌ Fails! (5 is NOT less than 3)
assert "cat" in "dog"           # ❌ Fails! ("cat" is NOT in "dog")

# In our tests, we use assert to verify agent behavior:
response = agent.chat("Find flights to Paris")
assert "flight" in response.lower()  # ✅ Pass if response mentions flights
                                     # ❌ Fail if response doesn't mention flights
```

**Por que usar `assert`?**

- Verifica automaticamente se o seu agente funciona corretamente
- Falha imediatamente quando algo está errado
- Facilita rodar centenas de testes automaticamente
- Ajuda a detectar bugs antes que os usuários os vejam

Agora vamos ver como usamos o `assert` para testar nosso sistema multi-agente:

---

**Nível 1: Teste Unitário de Especialistas Individuais**

Objetivo: Verificar que cada agente especialista funciona corretamente de forma isolada, independente do orquestrador.

```python
# Test that the flight specialist can handle flight queries correctly
# This tests ONLY the specialist, not the routing to it

import pytest
from ibm_watsonx_orchestrate import Agent

def test_flight_specialist_search():
    """
    Test that flight_specialist correctly uses search_flights tool
    and returns flight information
    """
    # Load the specialist agent
    agent = Agent.from_yaml("flight-specialist-agent.yaml")
    
    # Send a query directly to the specialist
    response = agent.chat("Find flights from NYC to LAX on Dec 15")
    
    # Verify the response contains flight information
    assert "flight" in response.lower() or "airline" in response.lower()
    assert "NYC" in response or "New York" in response
    assert "LAX" in response or "Los Angeles" in response
    
def test_flight_specialist_with_mock_tools():
    """
    Test specialist behavior with mock tools to avoid external API calls
    """
    # Create mock tool that returns predictable data
    def mock_search_flights(origin, destination, date):
        return {
            "flights": [
                {"airline": "United", "price": 350, "departure": "08:00"},
                {"airline": "Delta", "price": 375, "departure": "10:30"}
            ]
        }
    
    # Load agent and replace tool with mock
    agent = Agent.from_yaml("flight-specialist-agent.yaml")
    agent.tools["search_flights"] = mock_search_flights
    
    response = agent.chat("Find flights from NYC to LAX")
    
    # Verify agent used the tool and formatted results
    assert "United" in response
    assert "350" in response or "$350" in response
```

**Por Que Fazer Teste Unitário dos Especialistas?**

- Verifica se as tools de cada especialista funcionam corretamente
- Testa a formatação de resposta do especialista
- Garante que o especialista trata erros de forma elegante
- Mais rápido do que testar através do orquestrador
- Mais fácil de depurar quando ocorrem problemas

**Nível 2: Teste de Integração do Roteamento**

Objetivo: Verificar que o orquestrador encaminha corretamente as solicitações para os especialistas apropriados.

```python
def test_orchestrator_routes_to_flight_specialist():
    """
    Test that orchestrator recognizes flight queries and routes to flight_specialist
    """
    # Load the orchestrator agent
    orchestrator = Agent.from_yaml("travel-concierge-agent.yaml")
    
    # Ask about flights
    response = orchestrator.chat("I need to book a flight to Paris")
    
    # Check that response contains flight information
    # (indicating flight_specialist was called)
    assert "flight" in response.lower()
    
    # You can also check orchestrator's internal logs if available
    # to verify which collaborator was called

def test_orchestrator_routes_to_hotel_specialist():
    """
    Test that orchestrator recognizes hotel queries
    """
    orchestrator = Agent.from_yaml("travel-concierge-agent.yaml")
    
    response = orchestrator.chat("Find me a hotel in Paris")
    
    # Verify hotel-related response
    assert "hotel" in response.lower() or "accommodation" in response.lower()

def test_orchestrator_handles_ambiguous_query():
    """
    Test that orchestrator asks clarifying questions for ambiguous requests
    """
    orchestrator = Agent.from_yaml("travel-concierge-agent.yaml")
    
    response = orchestrator.chat("I want to go to Paris")
    
    # Should ask what kind of help is needed
    assert "?" in response  # Contains a question
    assert any(word in response.lower() for word in ["flight", "hotel", "help"])
```

**Por Que Fazer Teste de Integração do Roteamento?**

- Verifica se as descrições e instruções do orquestrador funcionam
- Garante que o LLM encaminha para os especialistas corretos
- Testa casos extremos e consultas ambíguas
- Valida workflows com múltiplos especialistas

**Nível 3: Teste de Workflow Ponta a Ponta (End-to-End)**

Objetivo: Testar jornadas completas do usuário envolvendo múltiplos especialistas e turnos de conversa.

```python
def test_complete_trip_planning_workflow():
    """
    Test a realistic multi-turn conversation that uses multiple specialists
    """
    orchestrator = Agent.from_yaml("travel-concierge-agent.yaml")
    
    # Turn 1: Initial request
    response1 = orchestrator.chat("I want to plan a trip to Tokyo in March")
    assert "tokyo" in response1.lower()
    
    # Turn 2: Flight request
    response2 = orchestrator.chat("I need flights from New York")
    assert "flight" in response2.lower()
    
    # Turn 3: Budget constraint
    response3 = orchestrator.chat("My budget is $3000 total")
    assert "budget" in response3.lower() or "3000" in response3
    
    # Turn 4: Hotel request
    response4 = orchestrator.chat("What hotels do you recommend?")
    assert "hotel" in response4.lower()
    
    # Verify conversation context is maintained
    # (orchestrator should remember Tokyo, March, $3000 budget)
    assert "tokyo" in response4.lower() or "march" in response4.lower()

def test_error_recovery_workflow():
    """
    Test that system handles errors gracefully in multi-agent workflow
    """
    orchestrator = Agent.from_yaml("travel-concierge-agent.yaml")
    
    # Request with invalid date
    response = orchestrator.chat("Find flights to Paris on February 30")
    
    # Should handle gracefully, not crash
    assert response is not None
    assert "error" not in response.lower() or "invalid" in response.lower()
```

**Por Que Fazer Teste Ponta a Ponta?**

- Verifica que jornadas completas do usuário funcionam
- Testa a retenção de contexto entre os turnos
- Garante que os especialistas funcionam bem em conjunto
- Valida padrões de uso do mundo real

**Boas Práticas de Teste:**

1. **Comece com testes unitários** - Teste os especialistas individualmente primeiro
2. **Use tools mock** - Evite chamadas de API externas nos testes para velocidade e confiabilidade
3. **Teste o roteamento explicitamente** - Verifique se o orquestrador encaminha para os especialistas corretos
4. **Teste o contexto da conversa** - Garanta que as informações se propagam entre os turnos
5. **Teste cenários de erro** - Entradas inválidas, dados ausentes, falhas de tools
6. **Use consultas realistas** - Teste com linguagem real de usuário, não apenas termos técnicos
7. **Automatize os testes** - Rode os testes a cada mudança de código
8. **Teste incrementalmente** - Adicione testes à medida que adiciona especialistas

**Exemplo de Estrutura de Testes:**
```
tests/
├── test_specialists/
│   ├── test_flight_specialist.py
│   ├── test_hotel_specialist.py
│   ├── test_activity_planner.py
│   └── test_budget_advisor.py
├── test_routing/
│   └── test_orchestrator_routing.py
└── test_workflows/
    └── test_trip_planning_workflows.py
```

---

## Parte 7: Padrões Avançados

### Padrão 1: Workflow Sequencial

```yaml
instructions: |
  For trip planning:
  1. Get flights first (determines dates)
  2. Get hotels second (based on flight dates)
  3. Get activities third (based on location and dates)
  4. Get budget analysis last (based on all selections)
```

### Padrão 2: Roteamento Condicional

```yaml
instructions: |
  If user mentions budget constraints:
  - Route to budget_advisor FIRST
  - Get budget recommendations
  - Then route to other specialists with budget in mind
  
  If user has no budget constraints:
  - Route directly to relevant specialists
  - Offer budget analysis at the end
```

### Padrão 3: Refinamento Iterativo

```yaml
instructions: |
  For complex requests:
  1. Get initial options from specialist
  2. Present to user
  3. If user wants refinements:
     - Route back to same specialist with new criteria
     - Repeat until user satisfied
  4. Move to next specialist
```

### Padrão 4: Cadeia de Fallback

```yaml
instructions: |
  If primary specialist cannot help:
  1. Try secondary specialist
  2. If still cannot help, try general knowledge
  3. If still cannot help, escalate or admit limitation
```

---

## Exercícios

### Exercício 1: Adicionar um Novo Especialista (Fácil)

Adicione um "Car Rental Specialist" (especialista em aluguel de carros) ao sistema de viagens.

**Requisitos:**

- Crie o car-rental-specialist-agent.yaml
- Crie o car_rental_tools.py com funções de busca e reserva
- Atualize o travel_concierge para incluir o novo especialista
- Teste o roteamento para o especialista de aluguel de carros

**💡 Pergunte ao Bob:**
```
Bob, create a car_rental_specialist agent with tools for searching
and booking rental cars, and update the travel_concierge to route
car rental queries appropriately.
```

### Exercício 2: Implementar um Workflow Orçamento-Primeiro (Médio)

Modifique o orquestrador para sempre verificar o orçamento primeiro em solicitações de planejamento de viagem.

**Requisitos:**

- Atualize as instruções do travel_concierge
- Encaminhe para o budget_advisor antes de outros especialistas
- Use as restrições de orçamento ao encaminhar para outros especialistas
- Teste com solicitações restritas por orçamento

### Exercício 3: Criar um Domínio Diferente (Avançado)

Construa um sistema multi-agente para um domínio diferente (por exemplo, e-commerce, saúde, educação).

**Requisitos:**

- Projete de 3 a 4 agentes especialistas
- Crie um orquestrador com lógica de roteamento
- Implemente tools mock
- Teste workflows completos

**Exemplos de Domínios:**

- **E-commerce**: Busca de Produtos, Estoque, Checkout, Suporte
- **Saúde**: Agendamento, Prescrição, Faturamento, Prontuários
- **Educação**: Busca de Cursos, Matrícula, Tarefas, Notas

---

## Problemas Comuns

### Problema: O Orquestrador Não Está Roteando

**Sintomas**: O orquestrador tenta responder diretamente em vez de encaminhar

**Soluções:**

1. Torne as descrições dos especialistas mais específicas
2. Adicione regras de roteamento explícitas nas instruções do orquestrador
3. Garanta que os collaborators estejam listados corretamente
4. Verifique se os agentes especialistas existem e foram importados

### Problema: Contexto Perdido Entre Agentes

**Sintomas**: O especialista não tem informações da conversa anterior

**Soluções:**

1. Atualize o orquestrador para repassar o contexto explicitamente
2. Inclua detalhes relevantes ao rotear
3. Faça o orquestrador resumir as interações anteriores

### Problema: Roteamento Circular

**Sintomas**: Os agentes ficam encaminhando de um lado para o outro

**Soluções:**

1. Adicione condições claras de encerramento
2. Limite a profundidade do roteamento
3. Faça os especialistas indicarem quando terminaram
4. O orquestrador deve sintetizar, não reencaminhar

---

## Resumo

Nesta lição, você aprendeu:

✅ Quando e por que usar sistemas multi-agente  
✅ Como projetar agentes especialistas focados  
✅ Como criar agentes orquestradores com lógica de roteamento  
✅ Como gerenciar contexto e handoffs  
✅ Boas práticas para arquiteturas multi-agente  
✅ Padrões comuns e anti-padrões  

### Principais Conclusões

1. **Separação de Responsabilidades** - Cada agente tem um propósito claro e focado
2. **Roteamento Claro** - O orquestrador tem lógica explícita para decisões de roteamento
3. **Gerenciamento de Contexto** - As informações fluem suavemente entre os agentes
4. **Degradação Graciosa** - O sistema lida bem com erros e casos extremos
5. **Manutenibilidade** - Os especialistas podem ser atualizados de forma independente

### Próximos Passos

- Realize os exercícios para reforçar o aprendizado
- Tente construir sistemas multi-agente para os seus próprios casos de uso
- Explore padrões avançados como processamento paralelo
- Considere como monitorar e otimizar sistemas multi-agente

---

**Quer aprender mais?** Isso conclui o módulo avançado de orquestração multi-agente. Agora você pode aplicar esses padrões para construir sistemas de agentes sofisticados para qualquer domínio! 🚀

Para boas práticas de teste e deploy, volte para [Part 8: Testing & Deployment](../part8-deployment/README.md).
