# Sample Code Snippets

## Backend: User Authentication
```typescript
// controllers/authController.ts
import bcrypt from 'bcryptjs';
import jwt from 'jsonwebtoken';
import { User } from '../models/User';

export const register = async (req: Request, res: Response) => {
  try {
    const { email, password, firstName, lastName } = req.body;
    
    const existingUser = await User.findByEmail(email);
    if (existingUser) {
      return res.status(400).json({ error: 'User already exists' });
    }
    
    const hashedPassword = await bcrypt.hash(password, 12);
    const user = await User.create({
      email,
      passwordHash: hashedPassword,
      firstName,
      lastName
    });
    
    const token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET!, {
      expiresIn: '7d'
    });
    
    res.status(201).json({ user, token });
  } catch (error) {
    res.status(500).json({ error: 'Registration failed' });
  }
};

export const login = async (req: Request, res: Response) => {
  try {
    const { email, password } = req.body;
    
    const user = await User.findByEmail(email);
    if (!user) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    const isValidPassword = await bcrypt.compare(password, user.passwordHash);
    if (!isValidPassword) {
      return res.status(401).json({ error: 'Invalid credentials' });
    }
    
    const token = jwt.sign({ userId: user.id }, process.env.JWT_SECRET!, {
      expiresIn: '7d'
    });
    
    res.json({ user, token });
  } catch (error) {
    res.status(500).json({ error: 'Login failed' });
  }
};
```

## Backend: AI Chatbot Service
```typescript
// services/aiChatbot.ts
import { GoogleGenerativeAI } from '@google/generative-ai';

const genAI = new GoogleGenerativeAI(process.env.GOOGLE_GEMINI_API_KEY!);

export class AIChatbotService {
  private model = genAI.getGenerativeModel({ model: 'gemini-1.5-pro' });
  
  async generateResponse(userMessage: string, context: any): Promise<string> {
    const prompt = this.buildPrompt(userMessage, context);
    
    try {
      const result = await this.model.generateContent(prompt);
      const response = result.response;
      return response.text();
    } catch (error) {
      console.error('AI generation error:', error);
      return 'I apologize, but I\'m having trouble generating a response right now. Please try again.';
    }
  }
  
  private buildPrompt(userMessage: string, context: any): string {
    return `
You are CosmicAI, an expert Vedic astrologer.

User Context:
- Birth Details: ${context.birthDetails || 'Not provided'}
- Chat History: ${context.history || 'New conversation'}

User Message: ${userMessage}

Provide a helpful, accurate astrology response based on Vedic principles.
Keep it conversational and positive.
If birth details are missing, ask for them politely.
`;
  }
  
  async generateHoroscope(zodiacSign: string, period: string): Promise<any> {
    const prompt = `
Generate a ${period} horoscope for ${zodiacSign} sign.
Include sections: Overall, Love, Career, Health, Finance, Remedies.
Keep positive and actionable.
Format as JSON.
`;
    
    const result = await this.model.generateContent(prompt);
    return JSON.parse(result.response.text());
  }
}
```

## Frontend: Chat Component
```tsx
// components/Chat.tsx
'use client';

import { useState, useEffect, useRef } from 'react';
import { io, Socket } from 'socket.io-client';

interface Message {
  id: string;
  text: string;
  sender: 'user' | 'astrologer' | 'ai';
  timestamp: Date;
}

interface ChatProps {
  sessionId: string;
  isAI?: boolean;
}

export default function Chat({ sessionId, isAI = false }: ChatProps) {
  const [messages, setMessages] = useState<Message[]>([]);
  const [input, setInput] = useState('');
  const [isTyping, setIsTyping] = useState(false);
  const socketRef = useRef<Socket>();
  const messagesEndRef = useRef<HTMLDivElement>(null);
  
  useEffect(() => {
    socketRef.current = io(process.env.NEXT_PUBLIC_SOCKET_URL!);
    
    socketRef.current.emit('join-session', sessionId);
    
    socketRef.current.on('message', (message: Message) => {
      setMessages(prev => [...prev, message]);
      setIsTyping(false);
    });
    
    socketRef.current.on('typing', () => setIsTyping(true));
    socketRef.current.on('stop-typing', () => setIsTyping(false));
    
    return () => {
      socketRef.current?.disconnect();
    };
  }, [sessionId]);
  
  const sendMessage = async () => {
    if (!input.trim()) return;
    
    const message: Message = {
      id: Date.now().toString(),
      text: input,
      sender: 'user',
      timestamp: new Date()
    };
    
    setMessages(prev => [...prev, message]);
    socketRef.current?.emit('send-message', { sessionId, message });
    
    if (isAI) {
      socketRef.current?.emit('ai-message', { sessionId, message: input });
    }
    
    setInput('');
  };
  
  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  };
  
  useEffect(scrollToBottom, [messages]);
  
  return (
    <div className="flex flex-col h-full bg-gray-900 text-white">
      <div className="flex-1 overflow-y-auto p-4 space-y-4">
        {messages.map((msg) => (
          <div key={msg.id} className={`flex ${msg.sender === 'user' ? 'justify-end' : 'justify-start'}`}>
            <div className={`max-w-xs px-4 py-2 rounded-lg ${
              msg.sender === 'user' 
                ? 'bg-indigo-600' 
                : msg.sender === 'ai' 
                  ? 'bg-purple-600' 
                  : 'bg-gray-700'
            }`}>
              {msg.text}
            </div>
          </div>
        ))}
        {isTyping && (
          <div className="flex justify-start">
            <div className="bg-gray-700 px-4 py-2 rounded-lg">
              <div className="flex space-x-1">
                <div className="w-2 h-2 bg-gray-400 rounded-full animate-bounce"></div>
                <div className="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style={{animationDelay: '0.1s'}}></div>
                <div className="w-2 h-2 bg-gray-400 rounded-full animate-bounce" style={{animationDelay: '0.2s'}}></div>
              </div>
            </div>
          </div>
        )}
        <div ref={messagesEndRef} />
      </div>
      
      <div className="p-4 border-t border-gray-700">
        <div className="flex space-x-2">
          <input
            type="text"
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && sendMessage()}
            className="flex-1 px-4 py-2 bg-gray-800 border border-gray-600 rounded-lg focus:outline-none focus:border-indigo-500"
            placeholder="Type your message..."
          />
          <button
            onClick={sendMessage}
            className="px-6 py-2 bg-indigo-600 hover:bg-indigo-700 rounded-lg transition-colors"
          >
            Send
          </button>
        </div>
      </div>
    </div>
  );
}
```

## Frontend: Horoscope Component
```tsx
// components/HoroscopeCard.tsx
'use client';

import { motion } from 'framer-motion';
import { StarIcon } from '@heroicons/react/24/solid';

interface HoroscopeData {
  sign: string;
  period: string;
  overall: string;
  love: string;
  career: string;
  health: string;
  finance: string;
  luckyNumber: number;
  luckyColor: string;
}

interface HoroscopeCardProps {
  data: HoroscopeData;
  isPersonalized?: boolean;
}

export default function HoroscopeCard({ data, isPersonalized = false }: HoroscopeCardProps) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      className="bg-gradient-to-br from-indigo-900 to-purple-900 rounded-xl p-6 text-white shadow-xl"
    >
      <div className="flex items-center justify-between mb-4">
        <h3 className="text-2xl font-bold font-serif">{data.sign}</h3>
        <div className="flex items-center space-x-1">
          {[...Array(5)].map((_, i) => (
            <StarIcon key={i} className="w-5 h-5 text-yellow-400" />
          ))}
        </div>
      </div>
      
      <div className="space-y-4">
        <div>
          <h4 className="font-semibold text-lg mb-2">Overall</h4>
          <p className="text-gray-200">{data.overall}</p>
        </div>
        
        <div className="grid grid-cols-2 gap-4">
          <div>
            <h5 className="font-medium text-indigo-300">Love</h5>
            <p className="text-sm text-gray-300">{data.love}</p>
          </div>
          <div>
            <h5 className="font-medium text-indigo-300">Career</h5>
            <p className="text-sm text-gray-300">{data.career}</p>
          </div>
          <div>
            <h5 className="font-medium text-indigo-300">Health</h5>
            <p className="text-sm text-gray-300">{data.health}</p>
          </div>
          <div>
            <h5 className="font-medium text-indigo-300">Finance</h5>
            <p className="text-sm text-gray-300">{data.finance}</p>
          </div>
        </div>
        
        <div className="flex justify-between items-center pt-4 border-t border-indigo-700">
          <div className="text-sm">
            <span className="text-indigo-300">Lucky Number:</span> {data.luckyNumber}
          </div>
          <div className="text-sm">
            <span className="text-indigo-300">Lucky Color:</span> {data.luckyColor}
          </div>
        </div>
        
        {isPersonalized && (
          <motion.button
            whileHover={{ scale: 1.05 }}
            whileTap={{ scale: 0.95 }}
            className="w-full mt-4 py-3 bg-gradient-to-r from-yellow-500 to-orange-500 rounded-lg font-semibold hover:from-yellow-600 hover:to-orange-600 transition-all"
          >
            Get Detailed Report
          </motion.button>
        )}
      </div>
    </motion.div>
  );
}
```

## Database: Migration Script
```sql
-- migrations/001_initial_schema.sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  password_hash VARCHAR(255),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  date_of_birth DATE,
  time_of_birth TIME,
  place_of_birth VARCHAR(255),
  gender VARCHAR(10),
  profile_image_url VARCHAR(500),
  wallet_balance DECIMAL(10,2) DEFAULT 0,
  is_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE astrologers (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  bio TEXT,
  expertise TEXT[],
  languages TEXT[],
  experience_years INTEGER,
  rating DECIMAL(3,2),
  total_reviews INTEGER DEFAULT 0,
  hourly_rate DECIMAL(8,2),
  availability JSONB,
  is_online BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_phone ON users(phone);
CREATE INDEX idx_astrologers_rating ON astrologers(rating);
CREATE INDEX idx_astrologers_online ON astrologers(is_online);
```