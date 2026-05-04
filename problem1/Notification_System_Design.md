import React, { useState, useEffect } from 'react';
import { 
  Container, Typography, List, ListItem, ListItemText, 
  Chip, Button, ButtonGroup, Box, Divider, Paper 
} from '@mui/material';
import NotificationsIcon from '@mui/icons-material/Notifications';

const API_URL = "http://20.207.122.201/evaluation-service/notifications";

function App() {
  const [notifications, setNotifications] = useState([]);
  const [view, setView] = useState('all'); // 'all' or 'priority'
  const [readIds, setReadIds] = useState(new Set());

  // 1. Fetch data from the API (Requirement from Screenshot 272)
  useEffect(() => {
    fetch(`${API_URL}?limit=50`)
      .then(res => res.json())
      .then(data => setNotifications(data.notifications || []))
      .catch(err => console.error("Error fetching:", err));
  }, []);

  // 2. Logic to mark as Read (Requirement from Screenshot 272)
  const markAsRead = (id) => {
    setReadIds(prev => new Set(prev).add(id));
  };

  // 3. Logic for Priority Ranking (From Stage 1 instructions)
  const getPriorityScore = (n) => {
    const weights = { 'Placement': 3, 'Result': 2, 'Event': 1 };
    return (weights[n.Type] || 0) * 1000000000000 + new Date(n.Timestamp).getTime();
  };

  const displayedNotifications = view === 'priority' 
    ? [...notifications].sort((a, b) => getPriorityScore(b) - getPriorityScore(a)).slice(0, 10)
    : notifications;

  return (
    <Container maxWidth="md" style={{ marginTop: '2rem' }}>
      <Paper elevation={3} style={{ padding: '2rem' }}>
        <Typography variant="h4" gutterBottom align="center">
          <NotificationsIcon color="primary" /> Campus Notifications
        </Typography>

        <Box display="flex" justifyContent="center" mb={3}>
          <ButtonGroup variant="contained">
            <Button onClick={() => setView('all')} color={view === 'all' ? 'primary' : 'inherit'}>All</Button>
            <Button onClick={() => setView('priority')} color={view === 'priority' ? 'secondary' : 'inherit'}>Top 10 Priority</Button>
          </ButtonGroup>
        </Box>

        <List>
          {displayedNotifications.map((n) => (
            <React.Fragment key={n.ID}>
              <ListItem 
                button 
                onClick={() => markAsRead(n.ID)}
                style={{ backgroundColor: readIds.has(n.ID) ? '#f5f5f5' : '#e3f2fd', borderRadius: '8px', margin: '8px 0' }}
              >
                <ListItemText 
                  primary={<strong>{n.Message}</strong>} 
                  secondary={`${n.Timestamp} | ${n.Type}`} 
                />
                <Chip 
                  label={n.Type} 
                  color={n.Type === 'Placement' ? 'error' : n.Type === 'Result' ? 'warning' : 'default'} 
                />
              </ListItem>
              <Divider />
            </React.Fragment>
          ))}
        </List>
      </Paper>
    </Container>
  );
}

export default App;
