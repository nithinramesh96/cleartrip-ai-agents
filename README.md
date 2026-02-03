# ClearTrip AI Travel Agent System

An intelligent multi-agent system for automated travel planning, research, booking, and monitoring.

## 🎯 Problem Statement

Travelers face difficulties in:
- Researching destinations comprehensively
- Creating optimized itineraries
- Comparing booking options
- Monitoring travel plans

## 💡 Solution

A network of specialized AI agents that work together to provide end-to-end travel planning automation.

## 🏗️ Architecture

### Multi-Agent System
- **Research Agent**: Gathers destination information, attractions, tips
- **Planning Agent**: Creates detailed day-by-day itineraries
- **Booking Agent**: Finds and compares flight/hotel options
- **Monitor Agent**: Tracks bookings and sends alerts

### Tech Stack
- **LLM**: Groq API (Llama 3.1 70B)
- **Agent Framework**: Flowise (LangChain-based)
- **Orchestration**: n8n (workflow automation)
- **Deployment**: Docker containers

## 🚀 Features

- ✅ Natural language trip planning
- ✅ Context-aware agent collaboration
- ✅ Real-time itinerary generation
- ✅ Budget-optimized recommendations
- ✅ RESTful API interface

## 📊 Demo

[Add screenshots here]

### Sample Request:
```bash
curl -X POST http://localhost:5678/webhook/travel-planner \
  -H "Content-Type: application/json" \
  -d '{
    "destination": "Tokyo",
    "dates": "October 15-22, 2025",
    "duration": 7,
    "interests": "food, culture, technology",
    "budget": "mid-range",
    "travelers": 2
  }'
```

### Sample Response:
Complete travel plan including:
- Destination research with top attractions
- 7-day optimized itinerary
- Flight and hotel options
- Booking monitoring setup

## 🛠️ Installation

### Prerequisites
- Docker Desktop
- Groq API key (free tier)

### Setup
```bash
# Start Flowise
docker run -d --name flowise -p 3000:3000 -v ~/.flowise:/root/.flowise flowiseai/flowise

# Start n8n
docker run -d --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n

# Import agents into Flowise
# Import workflow into n8n
```

## 📈 Key Learnings

### Technical Skills Gained
- Multi-agent system design
- LLM orchestration and prompt engineering
- Workflow automation
- API integration
- Docker containerization

### AI/PM Concepts
- Agent specialization and collaboration
- Context management across agents
- Cost optimization (free tier APIs)
- Rate limit handling
- Error handling and fallbacks

## 🎯 Future Enhancements

- [ ] Add real booking API integration (Amadeus, Skyscanner)
- [ ] Implement user authentication
- [ ] Add frontend UI (React/Streamlit)
- [ ] Deploy to cloud (AWS/Railway)
- [ ] Add conversation memory
- [ ] Multi-language support
- [ ] Price tracking and alerts

## 💼 Portfolio Highlights

**For AI PM Interviews:**
- Designed multi-agent architecture from scratch
- Evaluated multiple LLM providers (Gemini vs Groq)
- Implemented agent orchestration patterns
- Cost-optimized solution ($0 spent)
- End-to-end system thinking

## 📝 License

MIT License
